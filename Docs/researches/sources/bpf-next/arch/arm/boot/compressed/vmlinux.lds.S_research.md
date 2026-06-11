# Research: sources/bpf-next/arch/arm/boot/compressed/vmlinux.lds.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/vmlinux.lds.S`
- Purpose: linker script for the compressed ARM kernel image, defining boot headers, code/data placement, GOT handling, appended piggy data, EFI data section, BSS/stack, and magic constants.
- Important symbols/config: `_start`, `_table_start`, `__piggy_size_addr`, `_got_start/_got_end`, `_edata`, `_edata_real`, `_magic_*`, `__bss_start`, `_end`, `__pecoff_*`.
- Dependencies/integration: tightly coupled with `head.S`, `efi-header.S`, and `boot/compressed/Makefile`; emits the header table consumed by bootloaders and decompressor code.
- Risks/study notes: it discards `.data` to enforce PIC-safe decompressor rules, except EFI stub data; the final `ASSERT(_edata_real == _edata)` guards against unexpected extra sections changing on-disk layout.
