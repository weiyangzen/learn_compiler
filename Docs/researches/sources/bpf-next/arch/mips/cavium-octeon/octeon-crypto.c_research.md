# Research: sources/bpf-next/arch/mips/cavium-octeon/octeon-crypto.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-crypto.c`
- Purpose: kernel-side save/restore wrapper for Octeon COP2 crypto state so kernel and userspace can safely share the hardware.
- Important symbols: `octeon_crypto_enable` and `octeon_crypto_disable`.
- Dependencies/config: COP2 helpers from `asm/cop2.h`, task stack status via `KSTK_STATUS(current)`, interrupt/preemption control, and per-task `thread.cp2` save area.
- Integration role: callers bracket hardware crypto operations with these helpers; enable returns prior CU2 ownership state encoded in `crypto_flags`.
- Risks: caller must always pair enable/disable; misuse can leave CU2 enabled or restore the wrong state; local IRQ disabling makes the critical section small but mandatory.
- Study notes: if the current task already owns CU2 in saved userspace state, kernel use steals it into `current->thread.cp2`; otherwise it snapshots the live kernel state into the caller-provided stack object.
