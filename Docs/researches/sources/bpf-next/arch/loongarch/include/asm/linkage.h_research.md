# Research: sources/bpf-next/arch/loongarch/include/asm/linkage.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/linkage.h`
Assembler linkage and symbol-start wrappers specialized for LoongArch, with CFI integration. It defines `SYM_FUNC_START/END` variants, code-start helpers, and a specialized `SYM_SIGFUNC_START` that emits full DWARF unwind annotations for signal trampolines and works around a libgcc bug by inserting a `nop`. Integration is assembly ABI/unwind correctness; the signal-frame CFI block is the most important part to study.
