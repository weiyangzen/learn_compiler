# Research: sources/bpf-next/arch/alpha/kernel/head.S

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/head.S`
Purpose: early Alpha kernel entry and a few PALcode-facing assembly stubs.
Important symbols: `__start` sets GP, current task pointer, initial stack, then calls `start_kernel`; `__smp_callin` performs PAL context switch for secondary CPUs; `cserve_ena`, `cserve_dis`, and `halt` wrap PAL calls.
Dependencies/integration: relies on PAL instructions (`PAL_halt`, `PAL_swpctx`, `PAL_cserve`) and Alpha ABI conventions; `CONFIG_SMP` gates secondary-CPU path.
Risks/study notes: very early boot assumptions are fixed and architecture-specific; the SRM interrupt-control helpers exist specifically because some PALcode manages masking itself.
