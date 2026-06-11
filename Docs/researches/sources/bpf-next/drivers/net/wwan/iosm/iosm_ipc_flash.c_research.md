# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.c`
- Purpose: implements ROM/PSI/EBL/FLS flashing transport over the devlink control channel, including EBL packet formatting, erase flows, SWID reads, and coredump-trigger detection during PSI boot.
- Important symbols: `ipc_flash_proc_format_ebl_pack`, `ipc_flash_send_receive`, `ipc_flash_boot_psi`, `ipc_flash_boot_ebl`, `ipc_flash_send_fls`, `ipc_flash_download_region`, `ipc_flash_full_erase`.
- Dependencies/integration: uses devlink I/O wrappers (`ipc_imem_sys_devlink_*`), MMIO execution-stage checks, devlink status notifications, and coredump entrypoints; it is the active protocol layer sitting above `iosm_ipc_imem_ops.c`.
- Risks: many raw casts (`u16 *`, `u32 *`, struct overlays on modem buffers) assume little-endian/alignment; `ipc_flash_proc_check_ebl_rsp()` logs entries when `error_code` is zero, which looks suspicious; large region writes trust firmware header fields and only partially validate size/state transitions.
- Study notes: follow the boot order `link_establish -> boot_psi -> boot_ebl -> set_capabilities/read_swid -> send_fls`; the split between ROM-path PSI transfer and pipe-based EBL/FLS transfer is the main behavioral boundary.
