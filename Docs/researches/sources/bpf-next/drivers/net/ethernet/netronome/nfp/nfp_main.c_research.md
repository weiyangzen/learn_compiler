# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.c`
- Purpose: top-level PF PCI driver: probe/remove/shutdown, firmware selection/loading/unloading, NSP initialization, board readiness wait, mailbox command transport, SR-IOV enable/disable, and integration of netdev/devlink/hwmon subsystems.
- Important symbols/config: `nfp_pci_device_ids`, `nfp_mbox_cmd()`, firmware search/load helpers (`nfp_net_fw_find()`, `nfp_fw_load()`), `nfp_pci_probe()`, `__nfp_pci_shutdown()`, and exported helpers like `nfp_pf_rtsym_read_optional()` / `nfp_pf_map_rtsym()` / `nfp_flash_update_common()`. Firmware policy keys such as `abi_drv_load_ifc`, `abi_drv_reset`, and `app_fw_from_flash` drive load behavior.
- Integration/risk notes: this is the driver orchestrator tying together `nfp_app`, `nfp_net`, devlink, hwmon, runtime symbols, NSP/MIP/RTSYM access, and SR-IOV state. Risks are lifecycle complexity, error-unwind correctness, multi-function firmware-load coordination (`ifcs`, `unload_fw_on_remove`), and dependence on external firmware symbols/hwinfo strings.
