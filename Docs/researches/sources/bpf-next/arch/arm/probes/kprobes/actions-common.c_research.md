# Research: sources/bpf-next/arch/arm/probes/kprobes/actions-common.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/actions-common.c`
- Purpose: common helpers for block transfer instructions and generic emulation paths shared across ARM/Thumb decode flows.
- Important symbols: `simulate_ldm1stm1()`, `simulate_stm1_pc()`, `simulate_ldm1_pc()`, `emulate_generic_r0_12_noflags()`, `emulate_generic_r2_14_noflags()`, `emulate_ldm_r3_15()`, `kprobe_decode_ldmstm()`.
- Dependencies: uses `__ffs`, opcode conversion helpers, `load_write_pc()`, `str_pc_offset`, and `arch_probes_insn`.
- Integration role: `kprobe_decode_ldmstm()` is a custom decoder action used by ARM and T32 action tables to decide whether a block transfer can run from a rewritten slot or must fall back to slower software simulation.
- Risks: block transfer semantics are subtle around base register overlap, PC in reglists, decrement/increment addressing, and writeback; the “optimized” path rewrites register lists and base register numbers, so table-side constraints matter.
- Study notes: this file is the bridge between decode-time register normalization and runtime slot execution for LDM/STM families.
