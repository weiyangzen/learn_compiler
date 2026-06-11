# Research: sources/bpf-next/drivers/firmware/efi/libstub/zboot-header.S

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-header.S`
- Purpose: hand-written DOS/PE header plus zboot metadata for compressed EFI kernel images.
- Important symbols/config: `__efistub_efi_zboot_header`, DOS signature, `"zimg"` image tag, payload offset/size fields, PE optional header, section table, optional `.sbat` and debug directory entries.
- Dependencies: `linux/pe.h`, build-time macros like `COMP_TYPE`, `MACHINE_TYPE`, `ZBOOT_EFI_PATH`, SBAT config.
- Integration role: makes the compressed image a valid EFI application while also carrying decompressor/payload metadata consumed by the stub.
- Risks/study notes: layout-sensitive assembly; section/file offsets and optional debug/SBAT entries must stay consistent with linker symbols and tooling expectations.
