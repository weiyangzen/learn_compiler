# Research: sources/bpf-next/drivers/virt/coco/efi_secret/efi_secret.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/efi_secret/efi_secret.c`
- Purpose: maps the EFI confidential-computing secret area, parses its GUID/length-delimited layout, and exposes each secret entry as a `securityfs` file under `secrets/coco`.
- Important symbols: `struct efi_secret`, `struct secret_header`, `struct secret_entry`, `efi_secret_map_area()`, `efi_secret_securityfs_setup()`, `efi_secret_unlink()`, `wipe_memory()`, platform driver `efi_secret_driver`.
- Dependencies/integration: uses EFI config table `efi.coco_secret`, `memremap()` for metadata, `ioremap_encrypted()` for the secret payload, and `securityfs` for userspace exposure.
- Risks: parsing is defensive but bounded only by `EFI_SECRET_NUM_FILES` and reported lengths; removal wipes data and sets GUID to `NULL_GUID` in place; setup creates `secrets` and `coco` dirs but error cleanup relies on `securityfs_remove()` of the parent dentry tree.
- Study notes: this code is mostly format parsing plus secure deletion behavior; the packed on-memory structs matter.
