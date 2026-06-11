# Research: sources/bpf-next/arch/arm/include/asm/vmlinux.lds.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vmlinux.lds.h`
Purpose: ARM linker-script macro library for kernel image layout. Key symbols/config: keep/discard policy macros for hotplug/MMU/exit sections, `PROC_INFO`, `IDMAP_TEXT`, `ARM_TEXT`, `ARM_UNWIND_SECTIONS`, `ARM_VECTORS`, `ARM_TCM`, `ARM_DISCARD`, `ARM_ASSERTS`, and `ARM_LMA`. Dependencies/integration: used by the ARM `vmlinux.lds.S`; ties linker layout to runtime symbols consumed by boot, unwinder, vector code, TCM, and procinfo scanning. Risks/study notes: this file is effectively ABI for section names/symbols; vector overlay/NOCROSSREFS behavior and discard policy are especially important.
