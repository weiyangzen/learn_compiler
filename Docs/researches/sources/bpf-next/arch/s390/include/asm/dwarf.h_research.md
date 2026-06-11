# Research: sources/bpf-next/arch/s390/include/asm/dwarf.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/dwarf.h`
Purpose/role: assembler convenience macros for CFI generation and a policy choice for where unwind info is emitted. It aliases `.cfi_*` directives and selects `.debug_frame` only for the kernel, but both `.eh_frame` and `.debug_frame` for vDSO builds.

Dependencies/integration: used by assembly sources that need unwind metadata. Study note: the section-selection behavior is build-mode sensitive and directly affects final binary size and runtime unwind sections.
