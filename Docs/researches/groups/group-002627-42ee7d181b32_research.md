## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.c`

Purpose: low-level 82xx hardware control and firmware command plumbing. This file spans BAR/CRB register access, PCI windowing, memory-agent reads/writes, MAC/promiscuous/filter programming, loopback/LRO/RSS/coalescing commands, and suspend/resume helpers.

Important symbols/configuration:
- `crb_128M_2M_map[]`, `crb_hub_agt[]`, `qlcnic_pci_get_crb_addr_2M()`, `qlcnic_pci_set_crbwindow_2M()`: translate 128M CRB addresses into direct or indirect 2M PCI BAR mappings for 82xx.
- `qlcnic_pcie_sem_lock()/unlock()`: shared hardware semaphore acquisition with `QLCNIC_PCIE_SEM_TIMEOUT`; writes `id_reg` with `adapter->portnum` on success.
- `qlcnic_ind_rd()/ind_wr()`: indirect register abstraction; 82xx uses dump-window registers, newer chips fall back to `QLCRD32` / `qlcnic_83xx_wrt_reg_indirect()`.
- `qlcnic_send_cmd_descs()`: common path to submit firmware command descriptors through TX ring 0 under queue lock.
- MAC/filter control: `qlcnic_82xx_sre_macaddr_change()`, `qlcnic_nic_add_mac()`, `qlcnic_nic_del_mac()`, `qlcnic_flush_mcast_mac()`, `__qlcnic_set_multi()`, `qlcnic_prune_lb_filters()`, `qlcnic_delete_lb_filters()`.
- Firmware config commands: `qlcnic_82xx_nic_set_promisc()`, `qlcnic_82xx_set_rx_coalesce()`, `qlcnic_82xx_config_hw_lro()`, `qlcnic_config_bridged_mode()`, `qlcnic_82xx_config_rss()`, `qlcnic_82xx_config_ipaddr()`, `qlcnic_82xx_linkevent_request()`.
- Memory access helpers: `qlcnic_pci_mem_access_direct()`, `qlcnic_pci_mem_read_2M()`, `qlcnic_pci_mem_write_2M()`, `qlcnic_set_ms_controls()`; these use `mem_lock` and TA control/status polling.
- Device lifecycle: `qlcnic_82xx_get_board_info()`, `qlcnic_82xx_config_led()`, `qlcnic_82xx_get_beacon_state()`, `qlcnic_82xx_shutdown()`, `qlcnic_82xx_resume()`.

Dependencies:
- Uses Linux MMIO and driver primitives: `readl/writel/readq/writeq`, locks, NAPI-visible state bits, `net_device` multicast/unicast iterators, DMA-safe memory access assumptions.
- Relies heavily on macros/types from `qlcnic.h` / `qlcnic_hdr.h`: request layouts, opcodes, register offsets, feature bits, adapter state bits, filter hash structs.
- Calls higher-level driver helpers defined elsewhere: `qlcnic_update_cmd_producer`, `qlcnic_get_mac_address`, `qlcnic_fw_cmd_set_mtu`, `qlcnic_start_firmware`, `qlcnic_up/down`, SR-IOV-specific helpers.

Integration role:
- This is the 82xx hardware backend exported through `qlcnic_hw.h` and wired into `qlcnic_main.c`’s `qlcnic_hw_ops` / `qlcnic_ops`.
- `qlcnic_init.c` depends on the memory and ROM access functions here during firmware/bootstrap.
- `qlcnic_io.c` depends indirectly on MAC-learning/filter operations and loopback cleanup behavior configured here.

Risks:
- CRB windowing and memory-agent code are lock-sensitive; wrong ordering can corrupt indirect accesses across CPUs.
- Many command paths ignore per-entry failures after best-effort cleanup, so MAC/filter state can drift from software lists.
- `qlcnic_config_bridged_mode()` toggles `QLCNIC_BRIDGE_ENABLED` with XOR even after an error path; the local flag may desynchronize from hardware.
- Busy-wait/poll loops (`udelay`, `MAX_CTL_CHECK`) can fail under hardware stalls and return partially applied state.
- Some routines assume firmware attachment or valid ring setup and will fail hard (`-EIO`) if lifecycle ordering is wrong.

Study notes:
- Read `qlcnic_send_cmd_descs()` first, then each `qlcnic_82xx_*config*` helper: most firmware commands are thin request-packers over this path.
- For register access, trace `qlcnic_ind_rd()/ind_wr()` and `qlcnic_82xx_hw_read_wx_2M()/write_wx_2M()` side by side.
- The multicast/promisc path in `__qlcnic_set_multi()` is the software policy layer feeding hardware MAC programming.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.h`

Purpose: shared hardware-facing declarations for 82xx/83xx operations, register-table indexing, mailbox command IDs, and exported 82xx helper prototypes.

Important symbols/configuration:
- `enum qlcnic_regs`: logical indices for shared register table entries like `QLCNIC_CRB_DEV_STATE`, `QLCNIC_PEG_ALIVE_COUNTER`, `QLCNIC_FW_API`.
- Access macros: `QLC_SHARED_REG_RD32/WR32` read/write `ahw->reg_tbl`; `QLCRDX/QLCWRX` use `ahw->ext_reg_tbl` for direct additional registers.
- Firmware/mailbox command numbers: `QLCNIC_CMD_*` constants define the firmware ABI used across init, config, stats, RSS/LRO, LED, vport, DCB, and driver-version calls.
- Mailbox response/ownership constants: `QLCNIC_GET_OWNER`, `QLCNIC_MBX_TIMEOUT`, `QLCNIC_MBX_RSP_OK`, async event markers.
- Ring limits: `QLCNIC_MAX_HW_TX_RINGS`, `QLCNIC_MAX_HW_VNIC_TX_RINGS`, `QLCNIC_MAX_TX_RINGS`, `QLCNIC_MAX_SDS_RINGS`.
- Prototypes expose the 82xx backend functions implemented in `qlcnic_hw.c`, plus firmware dump/save-state helpers.

Dependencies:
- Assumes `struct qlcnic_adapter`, `struct qlcnic_hardware_context`, mailbox arg structs, and ring structs defined elsewhere.
- Consumers include `qlcnic_main.c`, `qlcnic_init.c`, and likely 83xx code for shared command IDs.

Integration role:
- Central ABI/header layer between generic driver logic and hardware-specific implementations.
- `enum qlcnic_regs` plus `qlcnic_reg_tbl` in `qlcnic_main.c` are tightly coupled: index order must stay aligned.

Risks:
- Changing command IDs or enum ordering is ABI-breaking across the driver.
- The read/write macros bypass validation; incorrect `reg_tbl`/`ext_reg_tbl` population becomes silent MMIO corruption.

Study notes:
- Treat this file as the driver’s hardware contract.
- Map each exported prototype back to `qlcnic_hw.c` or `qlcnic_main.c` to understand which paths are 82xx-only versus generic dispatch.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_init.c`

Purpose: firmware/bootstrap support for 82xx: CRB address translation, ROM reads, POST/pinit, firmware image validation/loading, flash layout parsing, heartbeat/reset decisions, and firmware resource acquisition/release.

Important symbols/configuration:
- `crb_addr_xform[]`, `crb_addr_transform_setup()`, `qlcnic_decode_crb_addr()`: convert internal Phantom CRB addresses from ROM init tables into PCI-visible offsets.
- ROM access: `qlcnic_wait_rom_done()`, `do_rom_fast_read()`, `qlcnic_rom_fast_read()`, `qlcnic_rom_fast_read_words()`.
- POST/init path: `qlcnic_pinit_from_rom()` halts PEG/NIU/timers, parses CRB init tuples from ROM, writes filtered init values, then releases protocol engines.
- Firmware readiness checks: `qlcnic_cmd_peg_ready()`, `qlcnic_receive_peg_ready()`, `qlcnic_check_fw_status()`.
- IDC/bootstrap timing: `qlcnic_setup_idc_param()` reads per-device init/reset timeouts from ROM.
- Flash layout helpers: `qlcnic_get_flt_entry()`, `qlcnic_check_flash_fw_ver()`.
- Unified image parsing/validation: `qlcnic_get_table_desc()`, `qlcnic_validate_*()`, `qlcnic_get_data_desc()`, `qlcnic_get_fw_offs()`, `qlcnic_get_fw_version()`, `qlcnic_get_bios_version()`.
- Firmware reset heuristics: `qlcnic_check_fw_hearbeat()`, `qlcnic_need_fw_reset()`, `qlcnic_rom_lock_recovery()`.
- Load path: `qlcnic_request_firmware()`, `qlcnic_validate_firmware()`, `qlcnic_load_firmware()`, `qlcnic_release_firmware()`.

Dependencies:
- Uses ROM lock helpers and PCI semaphore helpers defined elsewhere.
- Calls into `qlcnic_pci_mem_write_2M()` from `qlcnic_hw.c` for loading bootloader/firmware into device memory.
- Depends on firmware blob layout structs (`uni_table_desc`, `uni_data_desc`, `qlcnic_flt_header`, `qlcnic_flt_entry`) and many ROM offset macros from `qlcnic.h`.

Integration role:
- Core of 82xx firmware bring-up invoked by `qlcnic_82xx_start_firmware()` in `qlcnic_main.c`.
- Supplies both “load from host file” and “load from flash” fallback behavior.

Risks:
- Unified ROM parsing trusts many offset/size fields after only minimal bounds checks; malformed images can still produce subtle bad offsets.
- `qlcnic_pinit_from_rom()` performs many raw register writes with skip lists; board-specific mistakes here are catastrophic.
- Firmware version/BIOS compatibility checks gate boot; mismatch handling is strict and may force maintenance mode.
- Heartbeat logic is simplistic: it detects a stuck counter, not deeper partial-failure modes.

Study notes:
- Follow the 82xx boot sequence in order: `qlcnic_can_start_firmware()` in `main` -> `qlcnic_request_firmware()/check_flash_fw_ver()` -> `qlcnic_pinit_from_rom()` -> `qlcnic_load_firmware()` -> `qlcnic_check_fw_status()`.
- The unified ROM validation helpers are the best place to understand the on-disk firmware container format visible to this driver.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_io.c`

Purpose: datapath implementation for transmit, receive, NAPI polling, RX buffer posting/refill, descriptor decoding, firmware async message handling, and loopback/MAC-learning support for both 82xx and 83xx.

Important symbols/configuration:
- TX descriptor helpers/macros: `qlcnic_set_tx_vlan_tci`, `qlcnic_set_tx_port`, `qlcnic_set_tx_flags_opcode`, `qlcnic_set_tx_frags_len`.
- RX/status decode macros: `qlcnic_get_sts_*`, LRO field extractors, 83xx-specific `qlcnic_83xx_*`.
- MAC learning/filter helpers: `qlcnic_mac_hash()`, `qlcnic_add_lb_filter()`, `qlcnic_send_filter()`, `qlcnic_82xx_change_filter()`.
- TX path:
  - `qlcnic_xmit_frame()` is the ndo start_xmit implementation.
  - `qlcnic_tx_pkt()` handles normal VLAN/checksum/TSO descriptors.
  - `qlcnic_tx_encap_pkt()` handles VXLAN encapsulation and UDP tunnel offloads.
  - `qlcnic_map_tx_skb()` / `qlcnic_unmap_buffers()` manage DMA mappings.
- RX path:
  - `qlcnic_alloc_rx_skb()`, `qlcnic_post_rx_buffers()` / `_nodb()`.
  - 82xx receive: `qlcnic_process_rcv()`, `qlcnic_process_lro()`, `qlcnic_process_rcv_ring()`.
  - 83xx receive: `qlcnic_83xx_process_rcv()`, `qlcnic_83xx_process_lro()`, `qlcnic_83xx_process_rcv_ring()`.
- NAPI/poll: `qlcnic_poll()`, `qlcnic_tx_poll()`, `qlcnic_rx_poll()`, and 83xx variants.
- Firmware async handling: `qlcnic_handle_fw_message()`, `qlcnic_handle_linkevent()`.
- Diagnostics: `qlcnic_82xx_process_rcv_ring_diag()`, `qlcnic_83xx_process_rcv_ring_diag()`.

Dependencies:
- Strongly tied to ring structures allocated/setup in `qlcnic_main.c` and `qlcnic_init.c`.
- Uses net core APIs: GRO, NAPI, checksum/VLAN helpers, DMA mapping, VXLAN encapsulation metadata.
- Calls hardware-operation helpers from other files: interrupt enable/disable, `qlcnic_update_cmd_producer()`, `qlcnic_sre_macaddr_change()`.

Integration role:
- This is the hot path once the device is up.
- `qlcnic_main.c` registers `qlcnic_xmit_frame()` and the NAPI add/del/enable/disable entry points here.
- Firmware link/loopback/DCB messages received through status rings feed back into device state and diagnostics.

Risks:
- TX ring accounting is subtle: header-copying for TSO/VXLAN advances `producer` before final doorbell, so descriptor availability calculations must stay exact.
- RX refill path allocates under load and can drop if replenishment fails; software free-list correctness is critical.
- MAC-learning uses shared hash tables and mixed locking (`spin_lock`, `spin_trylock`, unlocked lookups before locked mutation); races are possible under heavy traffic.
- VLAN tagging path rewrites skb data for in-band VLAN headers; misuse can break packet layout assumptions.
- Link event / firmware message parsing trusts descriptor word packing and opcode extraction.

Study notes:
- Start with `qlcnic_xmit_frame()` and `qlcnic_process_rcv_ring()` to understand descriptor lifecycle end to end.
- Compare 82xx and 83xx receive decode paths; the high-level flow is similar but descriptor formats differ materially.
- The MAC-learning behavior is split between TX-side proactive filter programming and RX-side loopback filter aging.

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
