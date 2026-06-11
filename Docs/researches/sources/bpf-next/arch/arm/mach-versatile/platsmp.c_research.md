# Research: sources/bpf-next/arch/arm/mach-versatile/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/platsmp.c`
- Purpose: shared holding-pen SMP implementation for boards without per-CPU release hardware.
- Important symbols: global `volatile int versatile_cpu_release`; `versatile_write_cpu_release()` with cache sync; `versatile_secondary_init()` clears the release flag and synchronizes with `versatile_lock`; `versatile_boot_secondary()` writes the target MPIDR, sends wakeup IPI, and waits for release to reset.
- Dependencies/integration: paired with `headsmp.S` and used by RealView/VExpress SMP ops.
- Risks/study notes: explicitly development-board-specific; visibility of `versatile_cpu_release` outside coherency is critical, hence manual cache synchronization.
