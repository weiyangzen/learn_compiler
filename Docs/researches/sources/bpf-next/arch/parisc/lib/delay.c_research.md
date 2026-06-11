# Research: sources/bpf-next/arch/parisc/lib/delay.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/delay.c`
- Purpose: microsecond delay implementation using PA-RISC control register 16 as a per-CPU clock source.
- Important symbols/deps: `__cr16_delay`, `__udelay`, `mfctl(16)`, `boot_cpu_data.cpu_hz`, `preempt_disable/enable`, and CPU migration handling via `smp_processor_id()`. Risk/study notes: correctness depends on CR16 monotonic behavior and per-CPU rebasing after migration; 32-bit rollover is called out as acceptable only within bounded delay sizes.
