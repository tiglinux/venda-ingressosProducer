# Venda de Ingressos Producer
A ticket Vendor Producer with Kafka ,Java, Log4j, Lombok and Maven.
## Requisites
- Java 17
- Maven
- Apache Kafka
## How to run
  1. Clone the repository:
     ```bash
     git clone https://github.com/tiglinux/venda-ingressosProducer
        ```
  2. Navigate to the project directory:
        ```bash
        cd venda-ingressosProducer
        ```
  3. Build the project using Maven:
       ```bash
       mvn clean package
       ```
  4. Run the application with JAVA command or Run the GeradorVendas.Java class in your IDE:
     ```bash
     java -jar target/venda-ingressosProducer-1.0-SNAPSHOT.jar
     ```
## Configuration
You can configure the Kafka broker address and create topic name in the Kafka Console with name "venda-ingressos".

## Necessary
Clone the kafka-consumer project to consume the messages produced by this application:
```bash
  git clone https://www.github.com/tiglinux/processamento-vendasConsumer
```
## Logging
The application uses Log4j for logging. You can configure the logging settings in the `log4j2.xml` file located in the `src/main/resources` directory.
## Developer
Tiago Ribeiro Santos
<br>
Email: tiago.programador@hotmail.com
<br>
Linkedin: https://www.linkedin.com/in/tiago-ribeiro-santos/
<br>
GitHub: http://www.github.com/tiglinux