# Research: sources/bpf-next/arch/arm/probes/uprobes/core.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/probes/uprobes/core.c`
- Implements the ARM arch hooks expected by generic uprobes: breakpoint encoding/recognition (`is_swbp_insn`, `set_swbp`), instruction analysis (`arch_uprobe_analyze_insn`), IXOL copy/setup/teardown, trap handling, and undef-hook registration at `device_initcall`.
- Important dependencies are ARM opcode helpers, the ARM probe decoder, `undef_hook`, and thread `trap_no` state. Study the `bpinsn` condition-code preservation, the “Thumb not yet support” rejection, and the use of `UPROBE_TRAP_NR` as a sentinel; risks are mis-restoring `trap_no`, mishandling simulated vs. single-step paths, or incorrect PC advance (`+4` on ARM state).
