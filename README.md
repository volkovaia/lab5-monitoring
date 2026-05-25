# lab5-monitoring
Запуск кластера Minikube, 4ГБ ОЗУ, 2 ядра CPU: 
```
minikube start --driver=docker --memory 4096 --cpus 2
```
<img width="974" height="353" alt="image" src="https://github.com/user-attachments/assets/bb89d578-9fd5-469b-b8c0-edf2ab204a6d" />
Установка стека мониторинга: 

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Также необходимо создать файл настроек helm (fix.yaml):
```
$finalFix = @"
grafana:
  image:
    repository: grafana/grafana
    tag: 10.4.2
# Эта строка предотвращает скачивание образа из интернета, потому что в ходе лабораторной работы его пришлось скачивать вручную
    pullPolicy: IfNotPresent
prometheus:
  prometheusSpec:
    image:
      repository: prom/prometheus
      tag: v2.47.0
    pullPolicy: IfNotPresent
    configReloaderImage:
      repository: quay.io/prometheus-operator/prometheus-config-reloader
      tag: v0.90.1
"@
$finalFix | Out-File -FilePath "fix.yaml" -Encoding utf8
```

Создание отдельного пространства имён – monitoring
```
helm install monitor prometheus-community/kube-prometheus-stack --create-namespace --namespace monitoring -f fix.yaml
```
Если после этой комнады
```
minikube kubectl -- get pods -n monitoring
```
Вы видите такое:
<img width="974" height="152" alt="image" src="https://github.com/user-attachments/assets/9366c85a-6f2d-4419-b603-362c4825678d" />

То вы удачливый человек. Если возникла ошибка ImagePullBackOff у prometheus-monitor, то можно загрузить образы вручную:
```
docker pull grafana/grafana:10.4.2
docker pull prom/prometheus:v2.47.0
docker pull quay.io/prometheus-operator/prometheus-config-reloader:v0.90.1
```
И после этого загрузка образов внутрь виртуальной машины minikube:
```
minikube image load grafana/grafana:10.4.2
minikube image load prom/prometheus:v2.47.0
minikube image load quay.io/prometheus-operator/prometheus-config-reloader:v0.90.1
```
Чтобы кластер мог работать в изолированном режиме, нужно использовать локальный кэш образов вместо обращения в интернет:
```
minikube ssh "sudo docker tag prom/prometheus:v2.47.0 quay.io/prom/prometheus:v2.47.0"
```

После того, как у всех подов будет статус Running, можно пробросить порт 3000 на локальный хост: 
```
minikube kubectl -- port-forward svc/monitor-grafana -n monitoring 3000:80
```
Команда для получения пароля (логин admin подходит, а вот стандартные пароли нет):
```
minikube kubectl -- get secret monitor-grafana -n monitoring -o jsonpath="{.data.admin-password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```
<img width="974" height="306" alt="image" src="https://github.com/user-attachments/assets/39416185-ec3f-462d-9b7f-b43b7f649783" />
<img width="974" height="481" alt="image" src="https://github.com/user-attachments/assets/3b56a457-4ed6-4f60-a3cf-94ee814b9b9c" />
Результаты мониторинга: 
<img width="974" height="483" alt="image" src="https://github.com/user-attachments/assets/20c09007-0901-46bb-b790-b77ed373e769" />
Значение 1 означает, что Prometheus успешно видит все компоненты (Grafana, Alertmanager, CoreDNS) и забирает из них данные
<br></br>
Результат мониторинга Grafana:
<img width="974" height="422" alt="image" src="https://github.com/user-attachments/assets/8eed143e-3739-4e5e-b3ea-8283e294ec01" />
<br></br>
Также можно построить графики по CPU и памяти:  

process_cpu_seconds_total  

Суммарное время использования процессора процессом Prometheus. Рост линии -> система работает, выполняет сбор метрик и обработку запросов в реальном времени
<img width="974" height="482" alt="image" src="https://github.com/user-attachments/assets/a21aabde-1396-4257-8253-a6ab8a9ce733" />
<br></br>
process_resident_memory_bytes 

Объём оперативной памяти, фактически занимаемой компонентами системы. Стабильный характер линии -> система работает штатно, без утечек памяти
<img width="974" height="478" alt="image" src="https://github.com/user-attachments/assets/4da8cd03-9460-481e-b4b1-418790325e49" />


