# Research: sources/bpf-next/arch/powerpc/include/asm/extable.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/extable.h`
Purpose: powerpc exception-table format definition using relative addresses plus a helper macro to emit entries. It supports fault-recovery fixups in inline asm.
Key symbols/config: `ARCH_HAS_RELATIVE_EXTABLE`, `struct exception_table_entry { int insn, fixup; }`, `extable_fixup()`, `EX_TABLE(_fault, _target)`.
Integration/risk/study: Relative encoding keeps tables position-independent and compact. Consumers must compute fixup addresses by adding the signed relative offset to the field location.
