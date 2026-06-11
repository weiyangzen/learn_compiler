# Research: sources/bpf-next/kernel/trace/rv/monitors/stall/stall.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/stall/stall.c`
Purpose/integration: per-task HA monitor timing how long a task stays enqueued without running; standalone RV monitor.  
Symbols/config/deps: module param `threshold_jiffies`; env `clk_stall` uses jiffy-based timers; guards reset timer on wakeup or preemption; trace handlers observe `sched_switch` and `sched_wakeup`. Uses generated `stall.h` and `rv/ha_monitor.h`.  
Risks/study notes: threshold granularity is jiffies, not ns; monitor treats wakeup of already-enqueued tasks as timer reset, so it measures starvation-like delay rather than total runnable lifetime.
