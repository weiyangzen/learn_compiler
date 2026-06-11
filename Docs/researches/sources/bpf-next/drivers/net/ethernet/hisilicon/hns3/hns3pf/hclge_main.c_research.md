# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c/chunk-c7753cde29b5-00001-of-00002_research.md` |
| 2 | 262144-356559 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c/chunk-c7753cde29b5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c7753cde29b5-00001-of-00002`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`

This chunk is the main PF-side control path for the Hisilicon HNS3/HCLGE Ethernet driver. It wires PCI device IDs, command queue dispatch, firmware capability/config queries, MAC/link management, reset handling, MSI-X vector allocation, RSS, flow director, loopback tests, buffer allocation, vport/VF resource setup, and MAC/VLAN table synchronization.

Important visible globals and tables include `ae_algo_pci_tbl`, `hns3_nic_test_strs`, `g_mac_stats_string`, `hclge_mgr_table`, `meta_data_key_info`, and `tuple_key_info`. These tables define supported PCI IDs, ethtool test/stat strings, LLDP manager-table entries, and flow-director TCAM key layout. `hclge_cmq_ops` connects command tracing hooks into the common command queue layer.

Core command/config symbols:
- `hclge_cmd_send()` wraps `hclge_comm_cmd_send()`.
- `hclge_get_cfg()`, `hclge_parse_cfg()`, `hclge_query_dev_specs()`, `hclge_get_cap()`, and `hclge_configure()` populate `hclge_dev`, `hclge_mac`, and `hnae3_ae_dev.dev_specs` from firmware descriptors.
- Many firmware commands rely on packed descriptor structs cast over `desc.data`, with explicit endian conversions using `cpu_to_le*()` and `le*_to_cpu()`.

Statistics and ethtool integration are substantial. `hclge_mac_update_stats()` selects old vs complete MAC statistics paths depending on `dev_specs.mac_stats_num`. `hclge_get_sset_count()`, `hclge_get_strings()`, `hclge_get_stats()`, and `hclge_get_mac_stat()` expose MAC/TQP counters and loopback test names. FEC statistics are queried through `HCLGE_OPC_QUERY_FEC_STATS`, accumulated into `hdev->fec_stats`, and exported by `hclge_get_fec_stats()`.

Resource setup starts from firmware-reported PF resources: `hclge_query_pf_resource()` sets TQP, packet-buffer, TX/DV buffer, and MSI counts. `hclge_alloc_tqps()`, `hclge_alloc_vport()`, `hclge_assign_tqp()`, `hclge_map_tqp()`, and `hclge_vport_setup()` create PF/VF vports and bind queues to functions. `hclge_init_msi()`, `hclge_get_vector()`, `hclge_put_vector()`, and `hclge_bind_ring_with_vector()` manage interrupt vectors and ring-to-vector mapping.

MAC/link management includes speed conversion tables, advertised/supported link mode conversion for SR/LR/CR/KR/backplane/copper, autonegotiation, FEC configuration, SFP/PHY queries, link status polling, and client notification. `hclge_update_link_status()` is the central link-change path: it queries MAC/PHY state, updates port info, notifies NIC/RoCE clients, configures MAC tunnel interrupts, and pushes link state to VFs.

Reset/error handling is a major integration role. Vector 0 multiplexes reset, mailbox, PTP, and hardware-error events. `hclge_misc_irq_handle()` disables the vector, classifies cause via `hclge_check_event_cause()`, schedules work, clears interrupt cause, and conditionally reenables the vector. Reset flow is split across `hclge_reset_prepare()`, `hclge_reset_wait()`, `hclge_reset_rebuild()`, `hclge_reset_err_handle()`, and `hclge_reset_subtask()`. Reset levels are prioritized by `hclge_get_reset_level()` as IMP > global > function > FLR.

The delayed service task is the coordination hub. `hclge_service_task()` runs error handling, reset handling, PTP cleanup, mailbox handling, and periodic work. Periodic work updates link status, syncs MAC/promisc/FD/VLAN tables, refreshes stats, updates port info, expires aRFS rules, and monitors VF heartbeat state.

Flow Director support is extensive. `hclge_init_fd_config()` discovers FD mode/allocation and programs active key fields. User ethtool rules, aRFS rules, and tc flower rules share `hclge_fd_rule` storage and TCAM/action programming through `hclge_fd_config_rule()`, `hclge_config_key()`, and `hclge_config_action()`. Rule state transitions use `HCLGE_FD_TO_ADD`, `HCLGE_FD_ACTIVE`, `HCLGE_FD_TO_DEL`, and `HCLGE_FD_DELETED`, synchronized under `fd_rule_lock`.

MAC/VLAN table management maintains software lists per vport and syncs them to hardware asynchronously. `hclge_update_mac_list()` queues additions/removals; `hclge_sync_mac_table()` drains pending state; `hclge_add_uc_addr_common()`, `hclge_rm_uc_addr_common()`, `hclge_add_mc_addr_common()`, and `hclge_rm_mc_addr_common()` issue firmware table commands. UMV space accounting is managed by `hclge_init_umv_space()`, `hclge_is_umv_space_full()`, and `hclge_update_umv_space()`.

Key dependencies visible in this chunk include Linux PCI/MSI-X APIs, netdevice/ethtool/flow-dissector APIs, PHY APIs, rtnl locking, kernel workqueues/timers/spinlocks/semaphores, and many local HNS3 headers: `hclge_cmd.h`, `hclge_dcb.h`, `hclge_main.h`, `hclge_mbx.h`, `hclge_mdio.h`, `hclge_regs.h`, `hclge_tm.h`, `hclge_err.h`, `hnae3.h`, `hclge_devlink.h`, and `hclge_comm_cmd.h`.

Risks and review points:
- Descriptor casting over `desc.data` is ABI-sensitive; struct layout, endian conversion, and descriptor count must match firmware exactly.
- Reset paths interleave mailbox work, client callbacks, command disabling, interrupt masking, and VF notification; ordering bugs can deadlock or leave hardware interrupts disabled.
- Several software shadow tables are updated asynchronously; missed state bits such as `HCLGE_VPORT_STATE_MAC_TBL_CHANGE` or `HCLGE_STATE_FD_TBL_CHANGED` can desynchronize hardware.
- Buffer allocation math depends on DCB/PFC, MPS alignment, TC count, and firmware-reported packet buffer sizes; underflow/fit checks are critical.
- Flow Director modes conflict between ethtool, tc flower, and aRFS; code enforces exclusivity via `fd_active_type`.
- Some compatibility paths intentionally treat `-EOPNOTSUPP` as nonfatal for older firmware, especially stats, SFP info, VF reset sync, and PF reset done.

Study notes: read this file as a PF control-plane orchestrator rather than a data-path implementation. The recurring pattern is: build firmware descriptor, send through `hclge_cmd_send()`, update driver shadow state, then schedule or notify clients. The most important state machines are reset handling, FD rule lifecycle, MAC table sync, and service-task scheduling.

### Chunk 2: `chunk-c7753cde29b5-00002-of-00002`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`

This chunk covers the PF-side HNS3/HCLGE Ethernet driver control plane: MAC address changes, PHY/MII ioctl handling, VLAN filtering/offload, port-base VLAN for VFs, MTU/TQP reset, pause/flow control, PCI/device init and reset rebuild, WoL, VF trust/spoof/rate controls, channel/RSS changes, SFP EEPROM access, and registration of the `hnae3_ae_ops` implementation.

Important symbols and entry points include `hclge_ops`, the driver’s `struct hnae3_ae_ops` dispatch table, plus module lifecycle `hclge_init()` / `hclge_exit()`. Major exported or integration-facing helpers visible here include `hclge_set_vlan_filter()`, `hclge_enable_vport_vlan_filter()`, `hclge_set_vport_mtu()`, `hclge_reset_tqp()`, `hclge_cfg_flowctrl()`, `hclge_update_port_base_vlan_cfg()`, `hclge_restore_*()` routines, and `hclge_query_scc_version()`. Hardware programming is mostly descriptor-command based through `hclge_cmd_setup_basic_desc()`, `hclge_comm_cmd_reuse_desc()`, and `hclge_cmd_send()` with opcodes such as `HCLGE_OPC_VLAN_FILTER_CTRL`, `HCLGE_OPC_VLAN_PORT_TX_CFG`, `HCLGE_OPC_CONFIG_MAX_FRM_SIZE`, `HCLGE_OPC_WOL_CFG`, and reset/SFP/query opcodes.

The VLAN code is a large integration hub. It maintains per-vport VLAN lists, hardware table state, deletion-failure bitmaps, VF VLAN fullness state, and port ingress/egress filter enablement. `hclge_need_enable_vport_vlan_filter()` folds together vport id, port-base VLAN state, VF trusted/promisc requests, PF user promiscuous mode, requested filter enablement, device capability bits, and actual VLAN list content. Port-base VLAN changes use `hclge_vlan_offload_cfg()` to program TX/RX tag insertion/stripping behavior, then update filter entries through `hclge_update_vlan_filter_entries()` or `hclge_modify_port_base_vlan_tag()`. VLAN state is protected mainly by `hdev->vport_lock`, while MAC list updates use `vport->mac_list_lock`.

Device initialization in `hclge_init_ae_dev()` performs PCI enablement and BAR mapping, command queue setup, capability/spec queries, queue/vport allocation and mapping, copper PHY setup, MAC/TSO/GRO/VLAN/TM/RSS/FD/PTP initialization, error handling, RX descriptor layout, WoL, devlink, state initialization, IRQ enablement, and service task scheduling. Reset rebuild in `hclge_reset_ae_dev()` repeats the hardware-facing portions and restores state such as spoof check, VF rates, WoL, RAS interrupts, and RX descriptor layout. Cleanup in `hclge_uninit_ae_dev()` unwinds VF rate/VLAN state, service state, PTP, MAC/FD tables, MDIO, interrupts, command queues, devlink, PCI, VLAN lists, and locks.

Dependencies are Linux kernel networking, PCI, PHY/MDIO, ethtool, workqueue/timer, bitmaps, locks, and HNS3 common layers. Visible external dependencies include `hnae3_*` core types and helpers, firmware command structures/opcodes, RSS/TM/FD/PTP helpers, MAC/PHY helpers, devlink, and PCI SR-IOV APIs. ABI-relevant behavior is exposed through `hnae3_ae_ops`, ethtool callbacks, ioctl paths, SR-IOV VF controls, Wake-on-LAN configuration, module EEPROM reads, and kernel module metadata.

Notable risks: VLAN state has several coupled software/hardware mirrors (`vlan_list`, `vlan_table`, `vf_vlan_full`, `vlan_del_fail_bmap`, `cur_vlan_fltr_en`, `tbl_sta`), so partial command failures can leave deferred cleanup paths important. Some helper calls intentionally ignore return values during cleanup or mailbox notification. Reset handling relies on state bits, semaphores, retry loops, and delayed service tasks; races with client init/uninit are explicitly guarded but still complex. The TQP reset loop uses polling and timeout logic, and MTU changes bring the PF client down/up while holding `vport_lock`. The SFP EEPROM reader assumes six descriptors and bounded chunk copies; callers loop until requested length is read.

Study notes: read this chunk as the PF adapter’s operation table implementation. The recurring pattern is: validate user/kernel request, translate it into HCLGE firmware descriptors, update cached driver state only after successful hardware programming, and schedule service-task resync when state may need deferred reconciliation. VLAN and reset paths are the densest areas and should be studied with the corresponding struct definitions and opcode layouts nearby.
