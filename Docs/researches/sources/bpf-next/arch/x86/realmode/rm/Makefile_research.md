# Research: sources/bpf-next/arch/x86/realmode/rm/Makefile

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/Makefile`
Purpose: builds the standalone 16/32/64-bit realmode payload (`realmode.bin`) plus relocation metadata (`realmode.relocs`). Important configuration: `realmode-y`, `wakeup-objs`, `pasyms.h` generation from `nm`, linker-script dependency on `realmode.lds`, `arch/x86/tools/relocs --realmode`, and `REALMODE_CFLAGS` with `_SETUP/_WAKEUP`. Dependencies: GNU ld/objcopy/nm, `arch/x86/tools/relocs`, `realmode.lds.S`, `BITS`, ACPI sleep config. Integration role: produces the exact transport artifacts later embedded by `rmpiggy.S`. Risks/study notes: object link order matters for video probing; reloc extraction is ABI-critical because runtime relocation logic assumes a specific count+offset layout.
