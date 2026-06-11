# Research: sources/bpf-next/scripts/gdb/linux/timerlist.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/timerlist.py`
Recreates `/proc/timer_list`-style output for hrtimers and clockevent devices. Important symbols are `ktime_get()`, `print_timer()`, `print_base()`, `print_cpu()`, `print_tickdevice()`, and `pr_cpumask()`, with behavior gated by several timer-related config constants. Dependencies are `cpus`, `rbtree`, `utils`, and exact timer-base/tick-device layouts. Risks are version/layout sensitivity and Python 3 arithmetic issues, especially `pr_cpumask()` using `/` where integer division would be safer.
