# Research: sources/bpf-next/arch/s390/kernel/vtime.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vtime.c`
- Implements virtual CPU timer accounting, steal-time accounting, MT scaling, and a per-CPU virtual timer list layered on the CPU timer.
- `do_account_vtime()` reads lowcore timer/clock deltas, updates user/system/guest/hardirq/softirq timers, computes steal time, and accounts scaled times for SMT utilization.
- Timer API consists of `init_virt_timer`, `add_virt_timer[_periodic]`, `mod_virt_timer[_periodic]`, and `del_virt_timer`; expiration is driven by `virt_timer_expire()` over a sorted global list.
- `vtime_task_switch()` and `vtime_flush()` move lowcore timing state between tasks and flush pending accounting, including steal time.
- Integration role: ties entry/exit timing, scheduler accounting, and virtual timer interrupts together; `vtime_init()` is called during CPU timer setup.
- Risks/study notes: shared timer list plus per-CPU accounting is subtle; SMT scaling math comes from `stcctm()` snapshots and deserves separate study if utilization numbers matter.
