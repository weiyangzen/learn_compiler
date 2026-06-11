# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_main.c

Source group: `group-002613-762b1abe13f1`
Grouped report: `Docs/researches/groups/group-002613-762b1abe13f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_main.c`
- Purpose: top-level PCI/netdev driver for NetXen. It owns probe/remove, interrupt/NAPI setup, netdev ops, firmware lifecycle orchestration, health monitoring/reset recovery, and sysfs diagnostics.
- Important symbols/configuration:
  - Module surface: PCI ID table, `module_param(auto_fw_reset, ...)`, `MODULE_FIRMWARE(NX_UNIFIED_ROMIMAGE_NAME)`.
  - Device bring-up/tear-down: `netxen_nic_probe()`, `netxen_start_firmware()`, `netxen_nic_attach()`, `__netxen_nic_up()`, `__netxen_nic_down()`, `netxen_nic_remove()`.
  - Interrupt model: INTx/MSI/MSI-X selection in `netxen_setup_intr()`, handlers `netxen_intr()`, `netxen_msi_intr()`, `netxen_msix_intr()`, NAPI poll `netxen_nic_poll()`.
  - TX path: `netxen_nic_xmit_frame()` builds command descriptors, maps DMA, invokes `netxen_tso_check()` for checksum/TSO/VLAN handling, and advances the firmware producer doorbell.
  - Recovery/health: `netxen_check_health()`, `netxen_fw_poll_work()`, `netxen_tx_timeout_task()`, `netxen_detach_work()`, `netxen_fwinit_work()`, plus shared device-state registers via `NX_CRB_DEV_STATE` / refcount helpers.
  - Diagnostics/sysfs: `diag_mode`, binary `crb`/`mem`/`dimm` files, and `bridged_mode`.
  - Optional IPv4 address synchronization under `CONFIG_INET`: notifier-based `netxen_config_ipaddr()` updates.
- Dependencies: everything in the NetXen stack (`netxen_nic_hw.c`, `netxen_nic_init.c`, unseen `netxen_nic.h`), plus PCI/netdev/NAPI/notifier/sysfs kernel subsystems.
- Integration role: this is the orchestration layer that wires PCI resources, hardware ops, firmware policy, datapath ring management, and user-visible netdev behavior together.
- Risks:
  - Complex state machine around `__NX_RESETTING`, `NX_CRB_DEV_STATE`, delayed work, and multi-function firmware ownership.
  - Probe/open paths interleave hardware setup, firmware load, netdev registration, and async polling; partial-failure cleanup must stay exact.
  - Sysfs `crb`/`mem` access exposes raw hardware access when `diag_mode` is enabled.
  - TX fast path is descriptor-dense and sensitive to fragment limits, ring availability, and DMA unwind correctness.
- Study notes: trace control flow from `probe()` to `start_firmware()` to `attach()/up()`. For failure handling, read the delayed-work reset path as a separate state machine. The IPv4 notifier code is optional but important for firmware destination-IP programming.
