# Research: sources/bpf-next/drivers/firmware/microchip/mpfs-auto-update.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/microchip/mpfs-auto-update.c`
Purpose: firmware-upload driver that writes PolarFire SoC bitstreams and optional bitstream-info blobs into flash, updates SPI directory entries, and asks the system controller to verify the upgrade image. Important symbols are flash-layout constants, `struct mpfs_auto_update_priv`, `mpfs_auto_update_prepare()`, `mpfs_auto_update_write_bitstream()`, `mpfs_auto_update_verify_image()`, `mpfs_auto_update_available()`, and `fw_upload_ops`. Dependencies: Microchip system-controller transaction API, MTD erase/write/read, firmware-upload core, and flash geometry. Integration role: managed uploader endpoint named `mpfs-auto-update`. Risks/study notes: image placement is derived from flash size and erase size, capped at 20 MiB per slot; cancellation is only checked after write; some boolean/error expressions use `if (ret | response->resp_status)`, which is functional but atypical and easy to misread.
