# Research: sources/bpf-next/include/linux/efi_embedded_fw.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/efi_embedded_fw.h`
Small EFI embedded-firmware discovery interface. `struct efi_embedded_fw_desc` describes firmware blobs by `name`, 8-byte prefix, total length, and SHA-256; `struct efi_embedded_fw` is explicitly marked private to the implementation but exposed for `lib/test_firmware.c`. It depends on list management and DMI matching (`touchscreen_dmi_table[]`), suggesting platform-specific firmware extraction keyed off DMI quirks. Integration role is narrow: consumers call `efi_get_embedded_fw()` by name to retrieve an in-memory blob. Risk is mostly maintenance/API leakage: the private struct is in a public header, and correctness depends on exact prefix/hash matching.
