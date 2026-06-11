# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_flash.c

Source group: `group-003199-572e5438fa83`
Grouped report: `Docs/researches/groups/group-003199-572e5438fa83_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_flash.c`
- Purpose: flash-image validation/download logic, direct flash access helpers, NVRAM read/write/validation, and firmware-script IOCTL translation for flash operations.
- Important symbols/configuration: `default_sas_nvram`, checksum helpers `esas2r_calc_byte_cksum` / `esas2r_calc_byte_xor_cksum`, `verify_fi`, `chk_boot`, `chk_cfg`, `calc_fi_checksum`, `fw_download_proc`, `esas2r_fm_api`, `esas2r_process_fs_ioctl`, `esas2r_flash_access`, `esas2r_read_flash_block`, `esas2r_nvram_{read_direct,write,validate,set_defaults,get_defaults}`.
- Dependencies/integration: builds VDA flash requests via `esas2r_build_flash_req`, uses SG builders for flash payload DMA, touches adapter heartbeat and flash-lock flags, accesses hardware doorbells/register windows, and updates adapter-visible metadata like `flash_rev`, `flash_ver`, and `image_type`.
- Integration role: this is the maintenance/control plane for firmware and persistent config. It supports full image download, direct NVRAM persistence, and lower-level FS-style commands that likely back sysfs/ioctl entry points elsewhere.
- Risks: upload is effectively not implemented here: `FI_ACT_UPSZ` reports metadata, but `FI_ACT_UP` falls through to invalid. The code uses many raw casts and word-walking patterns over binary blobs, which are layout- and alignment-sensitive. Flash access uses sleep/poll loops and temporarily disables interrupts. Validation is strict but mutation routines (`fix_bios`, `fix_efi`) rewrite image contents in-place before recomputing checksums, so image-format assumptions are hardcoded.
- Study notes: mentally split this into three flows: direct flash window access, high-level FM image download state machine (`FMTSK_*`), and NVRAM persistence. `verify_fi()` plus `fw_download_proc()` are the core of the firmware-update path.
