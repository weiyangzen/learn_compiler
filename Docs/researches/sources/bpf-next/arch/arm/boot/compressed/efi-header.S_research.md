# Research: sources/bpf-next/arch/arm/boot/compressed/efi-header.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/efi-header.S`
- Purpose: emits an ARM PE/COFF/EFI header into the compressed image so the kernel can be launched as an EFI application.
- Important symbols/config: `__initial_nops`, `__EFI_HEADER`, DOS `MZ` signature trick, PE/COFF headers, section table, `__efi_start`, and calculated sizes like `__pecoff_code_size`.
- Dependencies/integration: consumed from `head.S`; enabled by `CONFIG_EFI_STUB`; relies on linker symbols later defined in `vmlinux.lds.S`.
- Risks/study notes: this is binary-format-sensitive code, not ordinary boot logic; layout, alignment, and header fields are tightly coupled with linker script output.
