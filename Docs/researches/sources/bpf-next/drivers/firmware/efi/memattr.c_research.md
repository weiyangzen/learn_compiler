# Research: sources/bpf-next/drivers/firmware/efi/memattr.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/memattr.c`
- Purpose: reserve, validate, and apply the EFI Memory Attributes table to runtime mappings inside the kernel proper.
- Important symbols/config: `efi_memattr_init()`, `entry_is_valid()`, `efi_memattr_apply_permissions()`, global `efi_mem_attr_table`.
- Dependencies: early/mid boot memory mapping APIs, EFI memmap iteration, memblock reservation, arch-provided permission setter callback.
- Integration role: post-stub runtime hardening path that tightens permissions on EFI runtime regions according to firmware-provided per-range attributes.
- Risks/study notes: rejects suspicious descriptor sizes and huge entry counts; validation cross-checks each attributes-table entry against the runtime EFI memory map and current virtual-address installation.
