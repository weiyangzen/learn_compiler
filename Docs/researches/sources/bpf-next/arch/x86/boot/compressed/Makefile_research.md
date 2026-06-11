# Research: sources/bpf-next/arch/x86/boot/compressed/Makefile

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/Makefile`
- Purpose: builds the PIE compressed-kernel decompressor binary and packages the compressed payload (`piggy.S`) in the selected compression format.
- Important symbols/configuration: `KBUILD_CFLAGS` with `-fPIE`, `-ffreestanding`, `-fshort-wchar`; `vmlinux-objs-y`, `vmlinux-libs-*`, `mkpiggy`, `vmlinux.relocs`, `suffix-*` compression selection.
- Dependencies/integration: links boot decompressor objects, optional EFI stub library, startup library, SEV/TDX/ACPI/KASLR pieces, and `arch/x86/tools/relocs`; generates `../voffset.h` from linked `vmlinux`.
- Integration role: converts the uncompressed kernel ELF plus relocations into a compressed payload and builds the position-independent decompressor executable that unpacks it at boot.
- Risks: PIE/no-dynamic-linker/noexecstack assumptions are essential to early execution; generated relocation tables are appended to the payload and must stay synchronized with relocation handling in `misc.c`.
- Study notes: `sev-handle-vc.o` needs an include path into generated `arch/x86/lib` artifacts; `LDFLAGS_vmlinux` force-includes EFI entrypoints when `CONFIG_EFI_STUB=y`.
