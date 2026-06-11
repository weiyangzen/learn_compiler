# Research: sources/bpf-next/arch/s390/boot/vmlinux.lds.S

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/vmlinux.lds.S`
- Purpose: linker script for the s390 decompressor image, defining boot sections, embedded vmlinux metadata, relocation tables, compressed payload placement, secure-boot trailer, and strict zero-size assertions for forbidden dynamic-link sections.
- Important symbols/configuration: `ENTRY(startup)`, `BOOT_DATA`, `BOOT_DATA_PRESERVED`, decompressor stacks in `.bss`, `_vmlinux_info`, `_decompressor_syms_start/end`, `__vmlinux_relocs_64_start/end`, `_compressed_start/end`, `.sb.trailer`; asserts `.got.plt` is empty or reserved-only and `.plt`/`.rela.dyn` are empty.
- Dependencies/integration: drives many hard-coded symbols consumed by `startup.c`, `printk.c`, `pgm_check.c`, and boot assembly. ABI between linker output and C code is tight.
- Risks/study notes: comments document special cases such as `.bss` belonging to the decompressor, not decompressed kernel. Secure-boot trailer placement is alignment-sensitive.
