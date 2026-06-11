# Research: sources/bpf-next/arch/mips/cavium-octeon/cpu.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/cpu.c`
- Purpose: installs an Octeon-specific COP2 exception notifier that restores per-thread COP2 state on CU2 exceptions.
- Important symbols: `cnmips_cu2_call()` handles `CU2_EXCEPTION` by enabling `ST0_CU2`, restoring `current->thread.cp2` with interrupts masked, and returning `NOTIFY_BAD` to suppress default signal handling; `cnmips_cu2_setup()` registers via `cu2_notifier`; `early_initcall`.
- Dependencies/integration: relies on MIPS thread-status macros, CP0 status accessors, and `octeon_cop2_restore()`.
- Risks/study notes: very low-level exception path; correctness depends on precise interrupt/state ordering and kernel stack status manipulation.
