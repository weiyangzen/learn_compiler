# Research: sources/bpf-next/arch/powerpc/lib/sstep.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/lib/sstep.c`
Large instruction-analysis and single-step emulation engine for PowerPC, covering integer ops, branches, loads/stores, cache ops, FP/VMX/VSX access, prefixed ISA 3.1 instructions, and special cases like `dcbz`. Core symbols are `analyse_instr()`, `emulate_update_regs()`, `emulate_loadstore()`, and `emulate_step()`, supported by address/effective-address helpers, byte-reversal helpers, and the `quad.S` hooks. Dependencies span `pt_regs`, user access helpers, CPU feature tables, FP/VMX/VSX register shims, and text-patching ABI details; this is central to ptrace/kprobes/debug stepping correctness. Main risks are decode drift versus ISA evolution, endian/alignment corner cases, kernel-vs-user state handling for FP/VMX/VSX, and subtle correctness bugs in prefixed instruction forms and condition-code/XER updates.
