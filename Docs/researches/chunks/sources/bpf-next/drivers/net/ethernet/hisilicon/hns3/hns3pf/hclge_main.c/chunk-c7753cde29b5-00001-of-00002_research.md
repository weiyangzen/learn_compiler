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
