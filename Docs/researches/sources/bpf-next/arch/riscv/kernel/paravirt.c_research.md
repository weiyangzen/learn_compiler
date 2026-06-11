# Research: sources/bpf-next/arch/riscv/kernel/paravirt.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/paravirt.c`
- Purpose: paravirtual steal-time support via SBI STA shared-memory interface.
- Important symbols: `steal_acc`, early param `no-steal-acc`, per-CPU `steal_time`, `pv_time_cpu_online()`, `pv_time_steal_clock()`, `pv_time_init()`.
- Dependencies: SBI v2.0+ STA extension, cpuhotplug state registration, static calls/keys, per-CPU shared memory.
- Integration role: installs a paravirt steal-clock provider and optional rq accounting enablement.
- Risks: shared-memory reading relies on a sequence counter protocol; stale or odd sequence values trigger retry loops. If the SBI shmem setup fails on online/offline, accounting is unavailable.
- Study notes: `pv_time_init()` enables `paravirt_steal_enabled` unconditionally when STA is present, and `paravirt_steal_rq_enabled` unless booted with `no-steal-acc`.
