# Multithreaded matrix multiplication in Java

A producer–consumer implementation of matrix multiplication. A producer divides the computation into work items, a shared buffer holds pending work, and consumer threads process the items.

## Code walkthrough

Start with [Main.java](MatrixMultiplication/MatrixMultiplication/src/Main.java), then follow a [work item](MatrixMultiplication/MatrixMultiplication/src/WorkItem.java) from the [producer](MatrixMultiplication/MatrixMultiplication/src/Producer.java) through the [shared buffer](MatrixMultiplication/MatrixMultiplication/src/SharedBuffer.java) to a [consumer](MatrixMultiplication/MatrixMultiplication/src/Consumer.java).

## Run an experiment

From the repository root with a JDK installed, run the following in a working copy. Each run overwrites `output.txt` in the project directory.

```sh
cd MatrixMultiplication/MatrixMultiplication
javac -d build src/*.java
java -cp build Main
```

Use [config.properties](MatrixMultiplication/MatrixMultiplication/config.properties) to vary `NumConsumer` while keeping matrix dimensions, buffer size and sleep settings fixed. Save each run's output separately. Then repeat with a different `MaxBuffSize` to explore how queue capacity affects the workers.
