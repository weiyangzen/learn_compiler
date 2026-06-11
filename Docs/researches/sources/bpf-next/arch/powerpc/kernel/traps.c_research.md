# Research: sources/bpf-next/arch/powerpc/kernel/traps.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/traps.c`
- Purpose: central PowerPC exception/trap handling, signal delivery, instruction emulation, machine check/NMI paths, facility-unavailable handling, TM interactions, and emulated-instruction statistics.
- Important symbols/config: broad surface including `die()/oops_*()`, `_exception*()`, `system_reset_exception`, machine-check handlers, `do_program_check()`, `alignment_exception`, `facility_unavailable_exception`, TM unavailable handlers, `emulate_instruction()`, `emulate_math()`, and optional debugfs-backed `ppc_emulated`. Major configs: `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_VSX`, `CONFIG_ALTIVEC`, `CONFIG_PPC64`, `CONFIG_PPC_ADV_DEBUG_REGS`, `CONFIG_SPE`, `CONFIG_MATH_EMULATION`, `CONFIG_PPC_EMULATED_STATS`.
- Integration/risk/study notes: depends on many arch helpers (`tm.S`, `vecemu.c`, perf, kprobes, RTAS/OPAL, paca/NMI state) and encodes many user/kernel-mode divergence rules. Main risks are context sensitivity and recoverability: several handlers must not enable IRQs, TM emulation may force aborts, and fault classification depends on exact MSR/ESR bits.
