# Research: sources/bpf-next/drivers/firmware/efi/embedded-firmware.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/embedded-firmware.c`
- Purpose: scans EFI boot-services code regions for known embedded peripheral firmware blobs selected by DMI match tables, verifies them by SHA-256, and caches them.
- Important symbols: `efi_embedded_fw_list`, `efi_embedded_fw_checked`, `efi_check_for_embedded_firmwares()`, `efi_check_md_for_embedded_firmware()`, `efi_get_embedded_fw()`.
- Dependencies: DMI match tables (visible use of `touchscreen_dmi_table`), EFI memory descriptors, SHA-256, memremap.
- Integration role: firmware extraction helper for device drivers/tests that need opaque vendor blobs embedded in firmware memory.
- Risks: scanning assumes firmware blobs live only in `EFI_BOOT_SERVICES_CODE` and start on 8-byte boundaries. That assumption is called out in comments and is the main limitation.
