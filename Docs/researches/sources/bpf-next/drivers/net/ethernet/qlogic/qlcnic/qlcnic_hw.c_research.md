# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.c

Source group: `group-002627-42ee7d181b32`
Grouped report: `Docs/researches/groups/group-002627-42ee7d181b32_research.md`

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
