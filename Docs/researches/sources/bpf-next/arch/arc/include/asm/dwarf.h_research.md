# Research: sources/bpf-next/arch/arc/include/asm/dwarf.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/dwarf.h`
Abstracts CFI directives for ARC assembly. If `ARC_DW2_UNWIND_AS_CFI` is defined, macros expand to real `.cfi_*`; otherwise they become comment markers. Integration role is conditional unwind metadata generation without duplicating assembly sources. Risk is mainly tooling dependence on assembler support detection.
