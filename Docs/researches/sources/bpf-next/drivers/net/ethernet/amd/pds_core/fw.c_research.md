# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/fw.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/fw.c`
Firmware update pipeline over devcmd/devlink: chunked image download into `cmd_regs->data`, async install, async activate, and long-wait polling with devlink progress notifications. Important symbols are `pdsc_devcmd_fw_download_locked`, `pdsc_devcmd_fw_install`, `pdsc_devcmd_fw_activate`, `pdsc_fw_status_long_wait`, and `pdsc_firmware_update`; integration role is the devlink `.flash_update` backend. Study notes: the driver intentionally supports very long installs (`25 * 60` seconds), serializes image chunks with `devcmd_lock`, and delegates validation/selection semantics to firmware rather than doing format checks in-kernel.
