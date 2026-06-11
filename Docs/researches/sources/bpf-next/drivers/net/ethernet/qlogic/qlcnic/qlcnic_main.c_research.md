# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_main.c

Source group: `group-002627-42ee7d181b32`
Grouped report: `Docs/researches/groups/group-002627-42ee7d181b32_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_main.c`

Purpose: top-level PCI/network driver orchestration. This file owns probe/remove, PCI BAR mapping, interrupt mode selection, firmware-start sequencing, netdev setup, attach/detach/up/down flows, queue/ring sizing, health monitoring/reset recovery, SR-IOV/eSwitch integration hooks, and module registration.

Important symbols/configuration:
- Module params: `qlcnic_mac_learn`, `qlcnic_use_msi`, `qlcnic_use_msi_x`, `qlcnic_auto_fw_reset`, `qlcnic_load_fw_file`.
- Static hardware wiring:
  - `qlcnic_pci_tbl[]` PCI IDs.
  - `qlcnic_reg_tbl[]` backing `enum qlcnic_regs`.
  - `qlcnic_ops`, `qlcnic_vf_ops`, `qlcnic_hw_ops`: function-pointer dispatch tables binding generic paths to 82xx backend implementations.
- Netdev operations: `qlcnic_netdev_ops` binds open/close/xmit/features/FDB/VLAN/phys-port/VF controls.
- Probe/init pipeline: `qlcnic_probe()`, `qlcnic_setup_pci_map()`, `qlcnic_start_firmware()`, `qlcnic_setup_intr()`, `qlcnic_setup_netdev()`.
- Runtime lifecycle: `qlcnic_attach()`, `qlcnic_detach()`, `__qlcnic_up()`, `__qlcnic_down()`, reset helpers, suspend/resume/shutdown, AER handlers.
- Interrupt management: `qlcnic_enable_msix()`, `qlcnic_enable_msi_legacy()`, `qlcnic_82xx_setup_intr()`, `qlcnic_request_irq()`, `qlcnic_free_irq()`, ISR entrypoints.
- Ring/resource management: `qlcnic_alloc_sds_rings()`, `qlcnic_alloc_tx_rings()`, `qlcnic_alloc_adapter_resources()`, `qlcnic_setup_rings()`, queue-count setters/validators.
- Health/reset workqueue: `qlcnic_check_health()`, `qlcnic_fw_poll_work()`, `qlcnic_detach_work()`, `qlcnic_fwinit_work()`, `qlcnic_can_start_firmware()`.
- eSwitch/NPAR state: `qlcnic_initialize_nic()`, `qlcnic_set_eswitch_port_config()`, `qlcnic_init_pci_info()`, `qlcnic_reset_npar_config()`.

Dependencies:
- Pulls in nearly every subsystem file through headers and function pointers: `qlcnic_hw.c`, `qlcnic_init.c`, SR-IOV code, DCB helpers, 83xx-specific init and interrupt paths.
- Depends on Linux PCI/netdev frameworks, notifier chains, PM ops, AER, UDP tunnel offload registration.

Integration role:
- Central coordinator for the whole driver.
- It decides whether a device uses 82xx or 83xx ops, PF or VF behavior, MSI/MSI-X/legacy interrupts, single-queue or multi-queue, firmware-from-file versus flash, and whether the device enters maintenance mode.

Risks:
- Probe path is long with many error branches; partial-resource cleanup correctness is essential.
- State-bit transitions (`__QLCNIC_DEV_UP`, `__QLCNIC_RESETTING`, `__QLCNIC_START_FW`, `__QLCNIC_AER`) drive many paths and are easy to desynchronize.
- Firmware reset recovery is asynchronous and intertwined with rtnl, workqueue scheduling, and device-state registers; races are plausible.
- Interrupt vector fallback logic mutates ring counts after allocation attempts; queue count and irq-table assumptions must remain aligned.
- Maintenance-mode fallback leaves a reduced netdev registered; callers must handle that operationally distinct state.
- `qlcnic_schedule_work()` reinitializes `adapter->fw_work` on each schedule, so only one delayed-work slot exists for several distinct recovery/poll tasks.

Study notes:
- Read in this order: `qlcnic_probe()` -> `qlcnic_82xx_start_firmware()` / `qlcnic_83xx_init()` branches -> `qlcnic_setup_netdev()` -> `qlcnic_open()` / `__qlcnic_up()`.
- For recovery behavior, follow `qlcnic_fw_poll_work()` into `qlcnic_check_health()`, `qlcnic_detach_work()`, and `qlcnic_fwinit_work()`.
- The function-pointer tables near the top are the fastest way to see how generic driver events map into 82xx-specific code paths.
