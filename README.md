# 4th Assignment — Process Scheduling & Timing Diagrams

## Problem Statement

The arrival time for five processes to a system are as below:

| Process ID | Arrival Time | Estimated Processing Time |
|:----------:|:------------:|:-------------------------:|
| P1         | 5:30 PM (0)  | 5 unit time               |
| P2         | 5:33 PM (3)  | 1 unit time               |
| P3         | 5:40 PM (10) | 11 unit time              |
| P4         | 5:42 PM (12) | 5 unit time               |
| P5         | 5:45 PM (15) | 12 unit time              |

> **Note:** Arrival times are converted to relative units where P1's arrival (5:30 PM) = time 0. Each minute = 1 unit.

---

## 1. Multiprogramming System (FCFS — First Come First Served)

**Algorithm:** Non-preemptive. Processes are executed in the order of their arrival. Single processor.

### Gantt Chart

```
Time:  0    5  6       10                 21          26                    38
       |P1  |P2| idle  |       P3         |    P4     |         P5          |
       |=====|==|.......|=================|===========|=====================|
```

### Execution Trace

| Time Interval | Process | Event                                    |
|:-------------:|:-------:|:-----------------------------------------|
| 0 – 5         | P1      | P1 arrives at 0, starts immediately      |
| 5 – 6         | P2      | P1 finishes; P2 (arrived at 3) runs next |
| 6 – 10        | idle    | No process in ready queue                |
| 10 – 21       | P3      | P3 arrives at 10, starts immediately     |
| 21 – 26       | P4      | P3 finishes; P4 (arrived at 12) runs     |
| 26 – 38       | P5      | P4 finishes; P5 (arrived at 15) runs     |

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 5          | 5               | 0            |
| P2      | 3       | 1     | 6          | 3               | 2            |
| P3      | 10      | 11    | 21         | 11              | 0            |
| P4      | 12      | 5     | 26         | 14              | 9            |
| P5      | 15      | 12    | 38         | 23              | 11           |

- **Average Turnaround Time** = (5 + 3 + 11 + 14 + 23) / 5 = **11.2 units**
- **Average Waiting Time** = (0 + 2 + 0 + 9 + 11) / 5 = **4.4 units**

---

## 2. SJF Non-Preemptive (Shortest Job First)

**Algorithm:** When CPU is free, pick the process with the **shortest burst time** from the ready queue. Non-preemptive — once a process starts, it runs to completion.

### Gantt Chart

```
Time:  0    5  6       10                 21          26                    38
       |P1  |P2| idle  |       P3         |    P4     |         P5          |
       |=====|==|.......|=================|===========|=====================|
```

### Execution Trace

| Time Interval | Process | Ready Queue at Decision Point             |
|:-------------:|:-------:|:------------------------------------------|
| 0 – 5         | P1      | Only P1 available at time 0               |
| 5 – 6         | P2      | Only P2 waiting (burst=1)                 |
| 6 – 10        | idle    | No processes available                    |
| 10 – 21       | P3      | Only P3 available at time 10              |
| 21 – 26       | P4      | P4(5) vs P5(12) → P4 is shorter          |
| 26 – 38       | P5      | Only P5 remaining                         |

> **Observation:** For this particular dataset, SJF Non-Preemptive produces the **same result as FCFS** because at each decision point, the shortest job also happens to be the first one that arrived.

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 5          | 5               | 0            |
| P2      | 3       | 1     | 6          | 3               | 2            |
| P3      | 10      | 11    | 21         | 11              | 0            |
| P4      | 12      | 5     | 26         | 14              | 9            |
| P5      | 15      | 12    | 38         | 23              | 11           |

- **Average Turnaround Time** = (5 + 3 + 11 + 14 + 23) / 5 = **11.2 units**
- **Average Waiting Time** = (0 + 2 + 0 + 9 + 11) / 5 = **4.4 units**

---

## 3. SJF Preemptive (Shortest Remaining Time First — SRTF)

**Algorithm:** At every new arrival, compare the remaining time of the running process with the burst time of the new process. If the new process is shorter, **preempt**.

### Gantt Chart

```
Time:  0   3 4    6       10    12          17           26                    38
       |P1 |P|P1  | idle  | P3  |    P4     |     P3     |         P5          |
       |===|=|==  |.......|=====|===========|============|=====================|
         P1  P2 P1          P3      P4           P3              P5
```

### Detailed Execution Trace

| Time | Event | Running | Remaining Times | Decision |
|:----:|:------|:-------:|:----------------|:---------|
| 0    | P1 arrives | P1 | P1=5 | Only process → run P1 |
| 3    | P2 arrives | P1→P2 | P1=2, P2=1 | P2(1) < P1(2) → **preempt P1**, run P2 |
| 4    | P2 finishes | P1 | P1=2 | Resume P1 |
| 6    | P1 finishes | idle | — | No process available |
| 10   | P3 arrives | P3 | P3=11 | Only process → run P3 |
| 12   | P4 arrives | P3→P4 | P3=9, P4=5 | P4(5) < P3(9) → **preempt P3**, run P4 |
| 15   | P5 arrives | P4 | P4=2, P3=9, P5=12 | P4(2) is shortest → P4 continues |
| 17   | P4 finishes | P3 | P3=9, P5=12 | P3(9) < P5(12) → run P3 |
| 26   | P3 finishes | P5 | P5=12 | Only P5 → run P5 |
| 38   | P5 finishes | — | — | All done |

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 6          | 6               | 1            |
| P2      | 3       | 1     | 4          | 1               | 0            |
| P3      | 10      | 11    | 26         | 16              | 5            |
| P4      | 12      | 5     | 17         | 5               | 0            |
| P5      | 15      | 12    | 38         | 23              | 11           |

- **Average Turnaround Time** = (6 + 1 + 16 + 5 + 23) / 5 = **10.2 units**
- **Average Waiting Time** = (1 + 0 + 5 + 0 + 11) / 5 = **3.4 units**

---

## 4. Time Sharing System — Round Robin (Time Slice = 2)

**Algorithm:** Each process gets a maximum of 2 units of CPU time. If not finished, it goes to the back of the ready queue.

### Gantt Chart

```
Time: 0  2  4 5 6    10 12 14 16 18 20 22 23 25 27 29 31 33 34   38
      |P1|P1|P|P|idle|P3|P4|P3|P4|P5|P3|P4|P5|P3|P5|P3|P5|P3|P5 |
      |==|==|=|=|....|==|==|==|==|==|==|==|==|==|==|==|==|==|====|
               2 1           P4 is 1 unit
```

### Detailed Round-by-Round Trace

| Time | CPU | Ready Queue (remaining burst) | Event |
|:----:|:---:|:------------------------------|:------|
| 0–2  | P1  | [] | P1 runs (rem=3). Only process. |
| 2–4  | P1  | [] → [P2] at t=3 | P1 runs (rem=1). P2 arrives at 3. |
| 4–5  | P2  | [P1(1)] | P2 runs 1 unit, **finishes**. |
| 5–6  | P1  | [] | P1 runs 1 unit, **finishes**. |
| 6–10 | idle| [] | No processes until P3 arrives. |
| 10–12| P3  | [] → [P4] at t=12 | P3 runs (rem=9). P4 arrives at 12. |
| 12–14| P4  | [P3(9)] | P4 runs (rem=3). |
| 14–16| P3  | [P4(3)] → [P4(3),P5] at t=15 | P3 runs (rem=7). P5 arrives at 15. |
| 16–18| P4  | [P5(12), P3(7)] | P4 runs (rem=1). |
| 18–20| P5  | [P3(7), P4(1)] | P5 runs (rem=10). |
| 20–22| P3  | [P4(1), P5(10)] | P3 runs (rem=5). |
| 22–23| P4  | [P5(10), P3(5)] | P4 runs 1 unit, **finishes**. |
| 23–25| P5  | [P3(5)] | P5 runs (rem=8). |
| 25–27| P3  | [P5(8)] | P3 runs (rem=3). |
| 27–29| P5  | [P3(3)] | P5 runs (rem=6). |
| 29–31| P3  | [P5(6)] | P3 runs (rem=1). |
| 31–33| P5  | [P3(1)] | P5 runs (rem=4). |
| 33–34| P3  | [P5(4)] | P3 runs 1 unit, **finishes**. |
| 34–36| P5  | [] | P5 runs (rem=2). |
| 36–38| P5  | [] | P5 runs 2 units, **finishes**. |

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 6          | 6               | 1            |
| P2      | 3       | 1     | 5          | 2               | 1            |
| P3      | 10      | 11    | 34         | 24              | 13           |
| P4      | 12      | 5     | 23         | 11              | 6            |
| P5      | 15      | 12    | 38         | 23              | 11           |

- **Average Turnaround Time** = (6 + 2 + 24 + 11 + 23) / 5 = **13.2 units**
- **Average Waiting Time** = (1 + 1 + 13 + 6 + 11) / 5 = **6.4 units**

---

## 5. Multiprocessing System with Three Processors

**Algorithm:** FCFS with 3 CPUs. Each incoming process is assigned to an available CPU.

### Gantt Chart

```
CPU1:  |   P1 (0-5)  |  idle  |     P3 (10-21)      |   idle  |
CPU2:  |idle| P2(3-4) |  idle  |   P4 (12-17)  |     idle      |
CPU3:  |        idle          |    P5 (15-27)         |         |
       0    3  4  5          10  12    15   17   21        27
```

### Execution Trace

| Time | Event | CPU1 | CPU2 | CPU3 |
|:----:|:------|:----:|:----:|:----:|
| 0    | P1 arrives | P1 starts | idle | idle |
| 3    | P2 arrives | P1 running | P2 starts | idle |
| 4    | P2 finishes | P1 running | idle | idle |
| 5    | P1 finishes | idle | idle | idle |
| 10   | P3 arrives | P3 starts | idle | idle |
| 12   | P4 arrives | P3 running | P4 starts | idle |
| 15   | P5 arrives | P3 running | P4 running | P5 starts |
| 17   | P4 finishes | P3 running | idle | P5 running |
| 21   | P3 finishes | idle | idle | P5 running |
| 27   | P5 finishes | idle | idle | idle |

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 5          | 5               | 0            |
| P2      | 3       | 1     | 4          | 1               | 0            |
| P3      | 10      | 11    | 21         | 11              | 0            |
| P4      | 12      | 5     | 17         | 5               | 0            |
| P5      | 15      | 12    | 27         | 12              | 0            |

- **Average Turnaround Time** = (5 + 1 + 11 + 5 + 12) / 5 = **6.8 units**
- **Average Waiting Time** = (0 + 0 + 0 + 0 + 0) / 5 = **0.0 units**

> **Observation:** With 3 CPUs, every process gets a processor immediately upon arrival (no waiting), since at most 3 processes are active simultaneously.

---

## 6. Multiprocessing Time Sharing — 2 Processors, Time Slice = 2

**Algorithm:** Round Robin (quantum = 2) with 2 CPUs sharing a single ready queue.

### Gantt Chart

```
CPU1:  |P1(0-2)|P1(2-4)|P1(4-5)|idle |P3(10-12)|P4(12-14)|P4(14-16)|P5(16-18)|P5(18-20)|P5(20-22)|P5(22-24)|P5(24-26)|P5(26-28)|
CPU2:  |  idle  |P2(3-4)| idle          |P3(12-14)|P3(14-16)|P4(16-17)|P3(17-19)|P3(19-21)|P3(21-22)|   idle                       |
        0  2  3  4  5       10  12  14  16  17  18  19  20  21  22  24  26  28
```

### Detailed Execution Trace

| Time | Event | CPU1 | CPU2 | Ready Queue |
|:----:|:------|:----:|:----:|:------------|
| 0  | P1 arrives | P1 starts | idle | [] |
| 2  | P1 quantum done (rem=3) | P1 resumes (only process) | idle | [] |
| 3  | P2 arrives | P1 running | P2 starts | [] |
| 4  | P1 quantum (rem=1), P2 done | P1 resumes | idle | [] |
| 5  | P1 finishes | idle | idle | [] |
| 10 | P3 arrives | P3 starts | idle | [] |
| 12 | P3 quantum (rem=9), P4 arrives | P4 starts | P3 starts | [] |
| 14 | Both quantum done | P4 resumes (rem=1) | P3 resumes (rem=5) | [] |
| 15 | P5 arrives | P4 running | P3 running | [P5(12)] |
| 16 | Both quantum done | P5 starts | P4 starts (rem=1) | [P3(5)] |
| 17 | P4 finishes on CPU2 | P5 running | P3 starts (rem=5) | [] |
| 18 | P5 quantum (rem=10) | P5 resumes | P3 running | [] |
| 19 | P3 quantum (rem=3) | P5 running | P3 resumes | [] |
| 20 | P5 quantum (rem=8) | P5 resumes | P3 running | [] |
| 21 | P3 quantum (rem=1) | P5 running | P3 resumes (finishes at 22) | [] |
| 22 | P3 finishes, P5 quantum (rem=6) | P5 resumes | idle | [] |
| 24 | P5 quantum (rem=4) | P5 resumes | idle | [] |
| 26 | P5 quantum (rem=2) | P5 resumes | idle | [] |
| 28 | P5 finishes | idle | idle | [] |

### Performance Metrics

| Process | Arrival | Burst | Completion | Turnaround Time | Waiting Time |
|:-------:|:-------:|:-----:|:----------:|:---------------:|:------------:|
| P1      | 0       | 5     | 5          | 5               | 0            |
| P2      | 3       | 1     | 4          | 1               | 0            |
| P3      | 10      | 11    | 22         | 12              | 1            |
| P4      | 12      | 5     | 17         | 5               | 0            |
| P5      | 15      | 12    | 28         | 13              | 1            |

- **Average Turnaround Time** = (5 + 1 + 12 + 5 + 13) / 5 = **7.2 units**
- **Average Waiting Time** = (0 + 0 + 1 + 0 + 1) / 5 = **0.4 units**

---

## Comparison Summary

| Algorithm | Avg TAT | Avg WT | Best For |
|:----------|:-------:|:------:|:---------|
| 1. FCFS (Single CPU) | 11.2 | 4.4 | Simple batch systems |
| 2. SJF Non-Preemptive | 11.2 | 4.4 | Short jobs with known burst |
| 3. SRTF (SJF Preemptive) | 10.2 | 3.4 | Minimizing avg waiting time |
| 4. Round Robin (q=2) | 13.2 | 6.4 | Time-sharing / interactive |
| 5. Multi-CPU (3 CPUs, FCFS) | 6.8 | 0.0 | High throughput systems |
| 6. Multi-CPU (2 CPUs, RR q=2) | 7.2 | 0.4 | Multi-core time-sharing |

> **Key Takeaways:**
> - **SRTF** provides the best single-CPU performance (lowest avg WT = 3.4).
> - **Round Robin** has the highest waiting time due to frequent context switches, but ensures fairness.
> - **Multiprocessing with 3 CPUs** eliminates waiting entirely for this workload.
> - Adding more CPUs has a far greater impact than changing the scheduling algorithm.

---

## File Structure

```
4th_Assignment/
├── README.md
└── scheduling_simulation.py
```
