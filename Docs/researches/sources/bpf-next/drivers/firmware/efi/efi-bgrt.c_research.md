# Research: sources/bpf-next/drivers/firmware/efi/efi-bgrt.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/efi-bgrt.c`
- Purpose: validates and reserves the ACPI BGRT boot-logo image so userspace/kernel consumers can rely on it.
- Important symbols: globals `bgrt_tab`, `bgrt_image_size`, `efi_bgrt_init()`.
- Dependencies: ACPI BGRT table, EFI memory-type lookup, early remap, `efi_mem_reserve()`.
- Integration role: records a validated BGRT image address/size and prevents the image memory from being reclaimed.
- Risks: only accepts BMP magic and certain EFI memory types. Invalid tables are zeroed back out, so downstream code must tolerate absent BGRT data.
