# Chunk Research: chunk_5aa416c6c793_0001

Source path: `sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.c`
Line range: 1-9371

## Scope

This chunk contains the opening 9,371 lines of the HNS3 PF-side HCLGE Ethernet driver. It covers file-level includes, static tables, command queue wrappers, capability/config parsing, queue/vport allocation, packet buffer programming, MAC/link/FEC/autoneg handling, interrupt/reset/service-task orchestration, vector/RSS setup, promiscuous mode, flow director/aRFS/tc-flower offload, loopback and MAC/TQP start-stop paths, and most of the unicast/multicast MAC table management code.

The range ends in the first lines of `hclge_set_mac_addr()`. The body of that function, VLAN/MTU/reset-TQP/client-init/device-init/channel/LED/SFP/devlink-facing operation table code, and module init/exit are outside this chunk.

## APIs And Data Defined

Top-level driver metadata and constants include `HCLGE_NAME`, buffer sizing/reset timing constants, the PCI ID table `ae_algo_pci_tbl`, loopback ethtool test names, MAC statistics descriptors `g_mac_stats_string`, an LLDP manager table entry, flow-director metadata key tables, tuple key tables, the global `ae_algo`, and global workqueue pointer `hclge_wq`.

Command queue access is centralized through `hclge_cmd_send()`, which delegates to `hclge_comm_cmd_send()`. The local `hclge_cmq_ops` structure installs PF trace hooks for command send/get paths, including the special multi-descriptor trace format.

Statistics APIs include `hclge_mac_update_stats()`, ethtool stats count/string/value helpers, TQP stats aggregation through `hclge_comm_tqps_*`, FEC stats update/read helpers, and `hclge_get_mac_stat()`. MAC stats are version-sensitive: old firmware uses `HCLGE_OPC_STATS_MAC`, newer firmware queries register count and uses `HCLGE_OPC_STATS_MAC_ALL`.

Device discovery and configuration APIs include `hclge_query_function_status()`, `hclge_query_pf_resource()`, `hclge_get_cfg()`, `hclge_query_dev_specs()`, `hclge_configure()`, and `hclge_init_tc_config()`. These populate `hclge_dev`, `hnae3_ae_dev->dev_specs`, `hclge_mac`, queue descriptor counts, RSS sizes, TC/PFC state, UMV allocation targets, and feature capability bits.

Queue/vport/resource APIs include `hclge_alloc_tqps()`, `hclge_alloc_vport()`, `hclge_vport_setup()`, `hclge_map_tqp()`, `hclge_init_msi()`, `hclge_get_vector()`, `hclge_put_vector()`, `hclge_bind_ring_with_vector()`, and the ring-to-vector map/unmap wrappers. PF and VF vports are backed by `struct hclge_vport`; NIC and RoCE handles are initialized separately.

Packet buffer APIs include `hclge_buffer_alloc()` and its TX/RX/private/shared buffer calculation and command helpers. DCB/PFC support changes the allocation strategy, waterline programming, and whether private TC buffers are required.

MAC, PHY, link, and ethtool-facing link APIs include speed conversion/checking, supported/advertising link-mode construction, autoneg enable/get/restart/halt, SFP/PHY information reads, TP-port ksettings get/set, FEC set/get/stats, `hclge_mac_init()`, `hclge_cfg_mac_mode()`, `hclge_ae_start()`, `hclge_ae_stop()`, and loopback configuration helpers. Link updates notify NIC/RoCE clients and push VF link status.

Interrupt, reset, and service APIs include `hclge_misc_irq_handle()`, event classification/clearing, reset request priority selection, VF reset notification/synchronization, reset prepare/wait/rebuild/error handling, mailbox/error/reset/PTP/periodic service subtasks, and `hclge_task_schedule()`. The common service task multiplexes mailbox handling, reset handling, error recovery, PTP cleanup, link/status refresh, MAC/promisc/FD/VLAN sync, stats refresh, SFP/port update, and aRFS expiry.

RSS and classifier APIs include `hclge_get_rss()`, `hclge_set_rss()`, RSS tuple get/set, RSS TC mode initialization, `hclge_rss_init_hw()`, promisc-mode programming, flow director mode/allocation/key/action/TCAM programming, ethtool RXNFC add/delete/get/list, aRFS rule creation/expiry/clear, and tc-flower add/delete parsing.

MAC table APIs in this chunk include MAC/VLAN command status decoding, descriptor VFID bitmap updates, MAC address packing, MAC/VLAN table add/remove/lookup, UMV space allocation/accounting, per-vport UC/MC software list updates, deferred MAC table sync, full vport MAC table removal, MAC list uninitialization, manager ethertype table initialization, VF MAC configuration, MAC address readout, and `hclge_update_mac_node_for_dev_addr()`. The chunk starts but does not complete `hclge_set_mac_addr()`.

## Control Flow

Initialization-oriented flow in this range is mostly bottom-up helper construction. Firmware/device configuration is read via command descriptors, parsed into `hclge_cfg` and `hnae3_dev_specs`, then copied into `hdev`. TQPs and vports are allocated, queues are assigned to vports, TQPs are mapped to PF/VF function IDs, MSI/MSI-X state is allocated, RSS and packet buffer state are prepared, and MAC/link defaults are programmed.

Command control flow follows a consistent pattern: initialize one or more `hclge_desc` values with `hclge_cmd_setup_basic_desc()`, fill a command-specific request struct over `desc.data`, set `NEXT` flags for multi-descriptor transactions, call `hclge_cmd_send()`, decode response fields and `desc.retval`, and log/return kernel-style negative errors.

Service control flow is event-driven but serialized through `hclge_wq` and state bits. Interrupts disable vector 0, classify the cause, schedule mailbox/reset/error work, clear the relevant source, and re-enable the vector only for non-reset/non-error cases. `hclge_service_task()` processes error, reset, PTP, mailbox, and periodic subtasks, then repeats high-priority subtasks after the periodic task in case periodic rescheduling delayed them.

Reset control flow has two queues of intent: `reset_pending` for hardware-observed resets and `reset_request`/`default_reset_request` for driver-requested resets. Priority is IMP > global > function > FLR. Reset prepare notifies RoCE/NIC clients down, syncs VFs, asserts function reset or handshakes for global/IMP reset, waits for hardware reset bits to clear, rebuilds the AE device/client stack, clears causes, notifies clients back up, and retries or marks reset failure on errors.

Link control flow reads PHY state first, then MAC firmware status, updates `hdev->hw.mac.link` only on transitions, refreshes port/SFP info on link up, notifies NIC and RoCE clients, configures MAC tunnel interrupts, and pushes VF link state when VFs are alive and in automatic link mode.

Flow director control flow validates requested flow shapes, converts masks and tuples into the HCLGE X/Y TCAM encoding, configures action data before key data, updates a sorted software rule list, and uses periodic sync for deferred aRFS and failed tc-flower delete cleanup. User ethtool rules, tc-flower rules, and aRFS rules are mutually constrained through `fd_active_type`.

MAC table control flow is intentionally deferred. Netdev-facing add/remove calls update per-vport software lists under `mac_list_lock`, set `HCLGE_VPORT_STATE_MAC_TBL_CHANGE`, and let the periodic service task delete first then add addresses outside the spinlock. Failed operations are moved back for retry; overflow flags control fallback promiscuous behavior and noisy logging.

## State And Data Effects

`hdev->state` is a central bitfield for service scheduling, statistics/FEC update exclusion, link updating, reset handling/failure, down/removing state, FD table/user-def changes, FD clear-all requests, PTP state, and service initialization. Many paths are guarded by `test_and_set_bit()` or `test_and_clear_bit()` to provide single-worker behavior.

`hdev->hw.mac` stores configured and requested speed, duplex, autoneg, link, media/module type, lane count, FEC ability/mode/user mode, supported/advertising link modes, PHY pointer, MAC ID, and MAC address. This state is mutated by firmware config parsing, SFP/PHY queries, ksettings changes, FEC configuration, link update, and MAC address update paths.

`hdev->vport[]` stores PF/VF software state: NIC/RoCE handles, TQP ownership, VF info, link state, MAC/VLAN list state, UMV usage, overflow promisc flags, alive/init bits, heartbeat timestamps, and reset notification flags. `hclge_vport_start()` restores blocked MAC/VLAN config after reset and `hclge_vport_stop()` clears init/alive state.

`hdev->fd_cfg`, `fd_rule_list`, `fd_bmap`, `hclge_fd_rule_num`, `fd_active_type`, and `fd_en` represent flow-director configuration and rule ownership. `fd_rule_lock` protects list and bitmap changes; user-def offsets have per-layer reference counts and are synced to hardware when changed.

`hdev->rss_cfg` shadows RSS key, algorithm, tuple input selection, and indirection table. `hclge_set_rss()` updates the shadow table before programming hardware; `hclge_rss_init_hw()` restores the whole RSS state after setup/reset.

`hdev->vector_status`, `vector_irq`, `num_msi_left`, and `num_msi_used` track MSI/MSI-X allocation. Vector 0 is reserved for misc events; NIC vectors are allocated from the remaining PF NIC vector range and mapped to rings through hardware commands.

`hdev->mac_stats` and `hdev->fec_stats` are cumulative software counters updated from firmware. MAC/FEC updates add hardware-returned deltas or counters into persistent driver storage and expose them through ethtool/client callbacks.

UMV and multicast capacity state is split between device-wide `max_umv_size`, `priv_umv_size`, `share_umv_size`, `used_mc_mac_num`, and per-vport `used_umv_num`. `vport_lock` protects shared accounting when addresses are added or removed.

## Dependencies

This chunk depends heavily on local HNS3 headers included at the top of the file: `hclge_cmd.h`, `hclge_dcb.h`, `hclge_main.h`, `hclge_mbx.h`, `hclge_mdio.h`, `hclge_regs.h`, `hclge_tm.h`, `hclge_err.h`, `hnae3.h`, `hclge_devlink.h`, `hclge_comm_cmd.h`, and `hclge_trace.h`.

It calls common HCLGE/HNAE3 helpers from sibling modules, including command helpers (`hclge_comm_cmd_send`, `hclge_comm_cmd_reuse_desc`), RSS helpers (`hclge_comm_*rss*`), TQP stats helpers, mailbox helpers (`hclge_mbx_handler`, VF link/reset mailbox functions), traffic-management helpers (`hclge_tm_port_shaper_cfg`), PFC/DCB helpers, MAC tunnel/error helpers, debug reset dump helpers, PTP cleanup helpers, and MAC/PHY start-stop helpers.

Kernel networking dependencies include ethtool stats/tests/RSS/RXNFC/FEC/ksettings APIs, tc flower `flow_cls_offload` and `flow_rule` dissector APIs, RFS acceleration (`rps_may_expire_flow`) behind `CONFIG_RFS_ACCEL`, PHY APIs, rtnl locking, PCI MSI/MSI-X APIs, IRQ/workqueue/timer APIs, list/hlist/spinlock/mutex primitives, and linkmode helpers.

Hardware dependencies are exposed through many firmware opcodes and registers: stats queries, PF resource/config/dev-spec queries, TQP mapping, buffer allocation/waterline commands, speed/duplex/autoneg/FEC/MAC mode commands, SFP/PHY queries, reset/status commands, MAC/VLAN table commands, FD TCAM/action/key/user-def commands, RSS commands, vector-ring mapping commands, and vector/reset/error status MMIO registers.

Several functions defined in this range are forward-declared at the top and consumed later outside this chunk, especially `hclge_set_mac_mtu()`, `hclge_init_vlan_config()`, `hclge_sync_vlan_filter()`, `hclge_reset_ae_dev()`, `hclge_restore_hw_table()`, `hclge_sync_promisc_mode()`, and the eventual `hnae3_ae_ops` table.

## Risks And Invariants

Command descriptor layout and endian conversion are core invariants. Most APIs cast `desc.data` to firmware-defined structs; wrong struct size, missing `NEXT` flags, or missing `cpu_to_le*`/`le*_to_cpu` conversions would silently corrupt command semantics.

Reset/service state bits are concurrency-sensitive. A lost set/clear on `HCLGE_STATE_*_SCHED`, `HCLGE_STATE_RST_HANDLING`, `HCLGE_COMM_STATE_CMD_DISABLE`, or link/FD change bits can leave interrupts disabled, mailbox work unprocessed, FD rules stale, or clients operating during reset.

Reset ordering is fragile. Clients must be notified down before reset, VFs must be told/synchronized where possible, command queue state is disabled during reset, firmware reset-done handshakes differ by reset type and firmware version, and failure retry logic must not loop forever.

MAC table accounting must match hardware table contents. UC entries consume UMV space; MC entries may share function-ID bitmaps and optionally use `mc_mac_size`; deferred add/delete retries must not double-free list nodes or leak UMV/multicast counts.

Flow director mode exclusivity is a behavioral contract. User ethtool rules, tc-flower rules, and aRFS rules share the same hardware TCAM and cannot be freely mixed. User-def offsets are limited to one active offset per layer, enforced by reference counts.

RSS/TC sizing must stay within device specs. `hclge_init_rss_tc_mode()` requires nonzero TC queue counts no larger than the RSS indirection table size and programs hardware with log2-rounded sizes while relying on the indirection table for the real queue limit.

Loopback, MAC enable/disable, and link wait logic can block or time out. Paths intentionally poll PHY/MAC state and may return `-EBUSY`; reset and stop paths must tolerate firmware disabling MAC independently.

The line boundary cuts `hclge_set_mac_addr()` after local variable initialization. Any report about device MAC address changing is incomplete without the continuation, which likely updates pause address, old/new UC list nodes, and `hdev->hw.mac.mac_addr`.

## Unresolved Cross-Chunk References

`hclge_set_mac_addr()` begins at lines 9367-9371 but its body continues after this chunk. The visible part validates only the function signature and first local `vport` binding; return paths and state updates are outside the range.

Several prototypes declared near the top are implemented after line 9371, including VLAN configuration/sync, MTU configuration, reset AE-device rebuild, promiscuous sync, hardware table restore pieces, and later lifecycle/device-init operations.

The `hnae3_ae_ops hclge_ops` table is outside this chunk, so this range defines many callbacks without showing the final exported operation mapping to the HNAE3 core.

Device initialization and teardown are only partially visible. This chunk includes many helpers used by init/reset, but `hclge_init_ae_dev()`, `hclge_uninit_ae_dev()`, `hclge_reset_ae_dev()`, PCI map/unmap, state init/uninit, WOL, devlink, channel, LED, module EEPROM, and module init/exit code are in later lines.

VLAN and MTU behavior is mostly outside the range, although service flow calls `hclge_sync_vlan_filter()` and `hclge_mac_init()` calls `hclge_set_mac_mtu()`. Their locking, hardware commands, and interactions with MAC/VLAN table state must be resolved in the next chunk.

MAC address management is split at the boundary. This chunk covers list/table helpers and device-address list-node preparation, but the public `set_mac_addr` implementation and subsequent ioctl/VLAN code must be read later to complete netdev-facing MAC semantics.
