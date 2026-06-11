# Research: sources/bpf-next/arch/arm64/include/asm/spinlock.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/spinlock.h`
Purpose: arch spinlock wrapper selection. It includes qspinlock/qrwlock backends, defines `smp_mb__after_spinlock()`, and hardcodes `vcpu_is_preempted()` to `false`. Study note: the comment ties this stub to `osq_lock()` assumptions, so changing it has nonlocal consequences.
