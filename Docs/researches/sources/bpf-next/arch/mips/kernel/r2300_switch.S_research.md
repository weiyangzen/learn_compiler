# Research: sources/bpf-next/arch/mips/kernel/r2300_switch.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/r2300_switch.S`
Purpose: R2300-specific low-level context switch routine `resume`.

Important symbols/configuration: Saves current `CP0_STATUS`, callee-saved registers, `ra`; restores next task state; updates `kernelsp`; conditionally refreshes stack canary on non-SMP stack protector builds.

Dependencies/integration: Relies on `THREAD_*` offsets, `cpu_save_nonscratch/cpu_restore_nonscratch`, `kernelsp`, and scheduler calling convention.

Risks: Ordering of restoring `$28/$29` and kernel stack pointer is explicitly race-sensitive; CP0 status masking logic is fragile arch glue.

Study notes: Small but critical ABI/kernel-context boundary; compare with `r4k_switch.S` for broader ISA support.
