## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_main.h`
Purpose: central PF-side driver contract for `hclge`, defining MMIO register layout, hardware limits, driver state, traffic-management/FD/PTP/VLAN/mailbox-related data structures, and cross-file function prototypes.

Important symbols/configuration: register bases and offsets (`HCLGE_VECTOR_*`, `HCLGE_RING_*`, `HCLGE_GRO_EN_REG`, reset registers), hard limits (`HCLGE_MAX_PF_NUM`, `HCLGE_RSS_IND_TBL_SIZE`, `MAX_FD_FILTER_NUM`, `HCLGE_VPORT_NUM`), device/vport state enums, MAC/PTP/FEC/FD/TM structs, and the main ownership objects `struct hclge_dev` and `struct hclge_vport`.

Dependencies: Linux net/core facilities (`phy`, `devlink`, timers, workqueues, kfifo, VLAN helpers), shared HNS3 headers (`hnae3.h`, `hclge_cmd.h`, `hclge_comm_*`, `hclge_ptp.h`), and firmware/command queue conventions exposed through those headers.

Integration role: every PF implementation file here hangs off `hclge_dev`/`hclge_vport`; mailbox, MDIO, PTP, register dump, and TM code all consume these fields and constants. The header also defines the ABI between modules via function prototypes and struct layouts.

Risks: this file is layout-critical. Many offsets/macros implicitly match firmware and MMIO layout; any drift breaks device programming. Large stateful structs mix locks, bitmaps, timers, and deferred work, so concurrency assumptions are distributed rather than localized. `#pragma pack(1)` around `struct hclge_vf_vlan_cfg` signals wire-format sensitivity.

Study notes: track `hclge_dev.state`, `reset_*`, `tm_info`, `rss_cfg`, and `vport[]` first; they are the control-plane backbone. FD rule modeling is nontrivial but clearly split into tuple/mask/action/config pieces. `hclge_read_dev`/`hclge_write_dev` are the core MMIO access wrappers.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mbx.c`
Purpose: PF mailbox control plane for VF-originated requests and PF-to-VF notifications, including MAC/VLAN management, queue/vector mapping, keepalive, MTU, RSS key reads, reset signaling, and link/VLAN status pushes.

Important symbols/configuration: `hclge_gen_resp_to_vf`, `hclge_send_mbx_msg`, `hclge_mbx_handler`, the opcode dispatch table `hclge_mbx_ops_list`, request/response helpers for ring-vector mapping, and notification helpers like `hclge_push_vf_link_status` and `hclge_push_vf_port_base_vlan_info`.

Dependencies: `hclge_main.h` for device/vport state and exported helpers, `hclge_mbx.h` for mailbox wire structs/opcodes, `hclge_comm_rss.h` for RSS storage, command-queue send path via `hclge_cmd_send`, and tracing via `hclge_trace.h`.

Integration role: this is the PF-side RPC server for VFs. It translates mailbox payloads into local driver operations, often by marking vport state and scheduling `service_task` rather than doing all work inline. It also acts as PF’s async notifier for reset, link, and VLAN state.

Risks: request validation is partial and opcode-specific. Ring-chain parsing validates `tqp_index` bounds but relies on mailbox format correctness. `hclge_mbx_request_handling` indexes `hclge_mbx_ops_list` directly with `req->msg.code`; safety depends on the command producer keeping codes within `HCLGE_MBX_OPCODE_MAX`. Some handlers mutate shared MAC/VLAN state and defer execution, so ordering with reset/service work matters.

Study notes: the cleanest path to understand behavior is `hclge_mbx_handler` -> `hclge_mbx_request_handling` -> handler. Watch the distinction between synchronous replies (`hclge_gen_resp_to_vf`) and one-way push messages (`hclge_send_mbx_msg`). `need_notify` and `HCLGE_VPORT_STATE_*` bits connect mailbox traffic to later service processing.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.c`
Purpose: PF-side MDIO and PHY integration layer, exposing clause-22 MDIO read/write over firmware commands, registering an MDIO bus, wiring the PHY to the netdev, and offering direct PHY register helpers.

Important symbols/configuration: MDIO bitfield macros (`HCLGE_MDIO_CTRL_*`, `HCLGE_MDIO_PHYID_*`, `HCLGE_MDIO_PHYREG_*`), command payload `struct hclge_mdio_cfg_cmd`, bus callbacks `hclge_mdio_read`/`hclge_mdio_write`, lifecycle helpers `hclge_mac_mdio_config`, `hclge_mac_connect_phy`, `hclge_mac_start_phy`, `hclge_mac_stop_phy`, and low-level `hclge_read_phy_reg`/`hclge_write_phy_reg`.

Dependencies: Linux PHY/MDIO core (`mii_bus`, `phy_device`, `mdiobus_register`, `phy_connect_direct`, `phy_start/stop/disconnect`), Marvell PHY flags, and HNS3 command queue opcodes from `hclge_cmd.h`.

Integration role: this file bridges the driver’s firmware-command transport and Linux phylib. After `hclge_mac_mdio_config`, the PF can use standard PHY infrastructure while still performing actual MDIO transactions through device commands.

Risks: only clause-22 style access is visible here. `phy_connect_direct` hardcodes `PHY_INTERFACE_MODE_SGMII` regardless of `mac->phy_if`, which may be intentional for supported boards but is a notable assumption. Reads/writes bail out if the command queue is disabled, so reset windows can surface as `-EBUSY`.

Study notes: follow the path `hclge_mac_mdio_config` -> `mdiobus_register` -> `mdiobus_get_phy` -> `hclge_mac_connect_phy`. `hclge_mac_adjust_link` is the critical callback that propagates PHY-resolved speed/duplex into MAC and flow-control programming.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.h`
Purpose: thin public header for PF-side MDIO/PHY routines.

Important symbols/configuration: prototypes for MDIO bus setup, PHY connect/disconnect/start/stop, and raw PHY register access.

Dependencies: `hnae3.h` for `struct hnae3_handle`; forward-declares `struct hclge_dev`.

Integration role: lets other PF modules call MDIO/PHY lifecycle helpers without exposing the private command struct details from `hclge_mdio.c`.

Risks: minimal by itself; API stability matters because these functions encode the only visible PHY-management entry points in this subset.

Study notes: pair directly with `hclge_mdio.c`; there is no additional policy here.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.c`
Purpose: PF-side PTP hardware clock implementation, covering PHC registration, timestamp configuration, TX/RX timestamp handling, cycle/time adjustment, and interrupt/firmware mode programming.

Important symbols/configuration: `hclge_ptp_adjfine`, `hclge_ptp_adjtime`, `hclge_ptp_gettimex`, `hclge_ptp_settime`, timestamp data-path hooks `hclge_ptp_set_tx_info`, `hclge_ptp_clean_tx_hwts`, `hclge_ptp_get_rx_hwts`, and lifecycle/config entry points `hclge_ptp_init`, `hclge_ptp_uninit`, `hclge_ptp_get_cfg`, `hclge_ptp_set_cfg`, `hclge_ptp_get_ts_info`, `hclge_ptp_cfg_qry`.

Dependencies: Linux PTP core (`ptp_clock_info`, `ptp_clock_register`), socket buffer timestamp helpers, kernel hwtstamp config types, MMIO via `readl`/`writel`, and PTP register definitions from `hclge_ptp.h`.

Integration role: this is the PHC backend for the driver. It programs device registers directly for current time/cycle tuning and ties netdev timestamp configuration to the hardware. Data-plane TX/RX paths call into the lightweight skb helpers here.

Risks: TX timestamping is effectively single-flight, guarded by `HCLGE_STATE_PTP_TX_HANDLING`; concurrent timestamp requests are dropped and counted as skipped. Several operations rely on mixing register reads with software locking to construct consistent timestamps. Failure in init destroys the just-created clock immediately.

Study notes: there are two layers of enablement: device capability bit (`HNAE3_DEV_SUPPORT_PTP_B`) and runtime state bit (`HCLGE_STATE_PTP_EN`). RX filter mapping collapses many user requests into broader hardware modes. `hclge_ptp_adjtime` falls back to full settime for deltas larger than the nsec adjustment mask.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.h`
Purpose: public PTP register map, configuration bit definitions, state container, and exported PF PTP API.

Important symbols/configuration: register offsets under `HCLGE_PTP_REG_OFFSET`, timestamp/time/cycle masks, flag bits (`HCLGE_PTP_FLAG_EN/TX_EN/RX_EN`), runtime structs `hclge_ptp_cycle` and `hclge_ptp`, firmware command payloads `hclge_ptp_int_cmd` and `hclge_ptp_cfg_cmd`, and the helper `hclge_ptp_get_hdev`.

Dependencies: Linux PTP/kernel timestamp headers and forward declarations for `hclge_dev`.

Integration role: defines the ABI shared between PTP implementation and the rest of the driver, especially the `hdev->ptp` layout and the register/command fields used by `hclge_ptp.c`.

Risks: register bit positions are hardware ABI. The `hclge_ptp` struct mixes data-plane counters, TX skb ownership, and lock-protected MMIO state, so consumers must respect those concurrency boundaries.

Study notes: `ptp_cfg` mirrors firmware configuration while `flags` track local enablement. The `ptp_clock_info` callbacks are embedded directly in `struct hclge_ptp`, making this header central to understanding callback-to-device resolution.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_regs.c`
Purpose: register-dump and diagnostics exporter for PF state, combining direct MMIO reads, command-queue queried 32/64-bit register sets, and DFX/diagnostic register blocks into a TLV-encoded buffer.

Important symbols/configuration: per-category register address lists, `enum hclge_reg_tag`, packed TLV/header structs, buffer builders `hclge_reg_get_header`/`hclge_reg_get_tlv`, fetchers `hclge_get_32_bit_regs`, `hclge_get_64_bit_regs`, DFX helpers (`hclge_query_bd_num_cmd_send`, `hclge_get_dfx_reg_len`, `hclge_get_dfx_reg`), and public APIs `hclge_get_regs_len`/`hclge_get_regs`.

Dependencies: MMIO constants from `hclge_main.h`, command queue access from `hclge_cmd.h`, device-spec data from `hnae3_ae_dev`, and ring layout from `hnae3_queue`/`kinfo`.

Integration role: supports an introspection/debug path that emits a self-describing binary blob: fixed header, then tagged register regions. It spans PCIe MMIO, queue-set registers, firmware-exposed query registers, and DFX diagnostic spaces.

Risks: output shape is tightly coupled to firmware-returned descriptor counts and the consumer’s TLV parser. Several length calculations assume descriptor payload width and multiply by raw `sizeof(data)` sizes; any command format change would invalidate the buffer contract. `hclge_get_regs` stops early on intermediate failures and can leave a partially filled buffer.

Study notes: separate the sources of data: direct MMIO (`hclge_fetch_pf_reg`), generic query commands (`QUERY_*_BIT_REG`), and DFX multi-BD commands. `HCLGE_REG_MAGIC_NUMBER` plus TLV tags form the binary framing ABI.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_regs.h`
Purpose: small public header for PF register-dump APIs.

Important symbols/configuration: prototypes for `hclge_query_bd_num_cmd_send`, `hclge_get_regs_len`, and `hclge_get_regs`.

Dependencies: `linux/types.h` and `hclge_comm_cmd.h` for `struct hclge_desc`; forward declarations for `hnae3_handle` and `hclge_dev`.

Integration role: exposes the diagnostic dump entry points to the rest of the driver without leaking the TLV implementation details.

Risks: the header is simple, but the signatures imply callers must allocate a buffer of exactly `hclge_get_regs_len()` bytes and accept that `hclge_get_regs()` is write-only with no returned filled-length.

Study notes: this is the top of the register dump API surface; all substantive format knowledge lives in `hclge_regs.c`.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.c`
Purpose: PF traffic-management implementation for scheduler hierarchy, queue/qset/priority/PG mappings, shaping, DWRR weights, pause/PFC programming, backpressure groups, and per-vport TC/RSS layout updates.

Important symbols/configuration: shaper math in `hclge_shaper_para_calc`, setup flows `hclge_tm_schd_init`, `hclge_tm_init_hw`, `hclge_tm_schd_setup_hw`, pause/PFC helpers (`hclge_mac_pause_en_cfg`, `hclge_pfc_pause_en_cfg`, `hclge_pause_setup_hw`), mapping functions (`hclge_up_to_tc_map`, `hclge_dscp_to_tc_map`, `hclge_vport_q_to_qs_map`), and many getter/debug query routines.

Dependencies: command opcodes/structs from `hclge_cmd.h` and `hclge_tm.h`, `hclge_main.h` for topology/state, `hclge_comm_rss.h` for RSS reinit in `hclge_reset_tc_config`, and device-version/capability gates via `hnae3`.

Integration role: this is the scheduler and flow-control policy engine for the PF. It translates `tm_info`, `hw_tc_map`, per-vport `kinfo->tc_info`, and device capabilities into firmware commands configuring the hardware transmit hierarchy and pause behavior.

Risks: behavior is highly version- and mode-dependent (`TC_BASE` vs `VNET_BASE`, DCB-supported vs not, V2 vs V3+). Queue-set encoding/decoding is bit-packed and easy to break. `hclge_tm_pri_vnet_base_shaper_qs_cfg` computes shaper params but does not write them, suggesting an intentionally incomplete helper or dead code path worth verifying elsewhere. Much of the setup is imperative and order-sensitive.

Study notes: understand the hierarchy first: user priority -> TC -> PG -> port, with qsets binding vports/queues into the tree. `hclge_tm_vport_tc_info_update` is the bridge between scheduler policy and queue layout exposed to upper layers. Pause/PFC handling is intertwined with TM because per-TC backpressure uses the same topology.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.h`
Purpose: TM/public control header defining command payload layouts, shaping field encodings, pause/PFC constants, and exported TM APIs.

Important symbols/configuration: command structs for qset/priority/PG mappings and shaping, bitfield macros for qset ID packing and shaper parameter packing, pause defaults, backpressure group geometry, and query/update function prototypes.

Dependencies: `hnae3.h` for queue/TC constants and generic bitfield helpers.

Integration role: shared contract between TM implementation and callers. It also encodes firmware-facing struct layouts for command descriptors, so it doubles as a transport ABI header.

Risks: packed field semantics are implicit in macros like `HCLGE_TM_QS_ID_*` and `hclge_tm_set_field`; misuse causes silent misprogramming. Consumers must know which opcodes are valid for getter helpers like `hclge_tm_get_pri_shaper` and `hclge_tm_get_pg_shaper`.

Study notes: read this alongside `hclge_tm.c`; the struct names map one-to-one to command opcodes there. The qset ID conversion comments are especially important for devices with extended qset numbering.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_trace.h`
Purpose: tracepoint definitions for PF mailbox traffic and command queue activity.

Important symbols/configuration: trace events `hclge_pf_mbx_get`, `hclge_pf_mbx_send`, command templates `hclge_pf_cmd_template` and `hclge_pf_special_cmd_template`, and sizing macros `PF_DESC_LEN`, `PF_GET_MBX_LEN`, `PF_SEND_MBX_LEN`.

Dependencies: Linux tracepoint infrastructure, `pci_name`, and the driver structs/types referenced in event payloads (`hclge_desc`, mailbox structs, `hclge_comm_hw`, `hclge_dev`).

Integration role: provides observability hooks used by mailbox and command paths. `hclge_mbx.c` explicitly enables tracepoint definitions with `CREATE_TRACE_POINTS` and emits mailbox send/receive events.

Risks: trace events copy whole descriptor/mailbox payloads into trace buffers; this is useful for debugging but may be noisy or sensitive. Event formatting assumes `hdev->vport[0].nic.kinfo.netdev` is valid when tracing.

Study notes: this is instrumentation-only, but the event payloads reveal the exact wire objects the driver considers important. The `TRACE_INCLUDE_*` footer indicates standard kernel trace header generation.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_cmd.h`
Purpose: VF-side command/header definitions for command queues, TQP/vector mappings, queried resources, queue control, link state, and device-spec payloads.

Important symbols/configuration: command queue validity bits, TQP register geometry (`HCLGEVF_TQP_REG_OFFSET`, `HCLGEVF_TQP_REG_SIZE`), vector-chain struct `hclgevf_ctrl_vector_chain`, query structs (`hclgevf_query_res_cmd`, `hclgevf_dev_specs_*_cmd`), queue config structs, and wrapper macro `hclgevf_cmd_setup_basic_desc`.

Dependencies: Linux I/O/types, shared `hnae3.h`, and common command definitions from `hclge_comm_cmd.h`.

Integration role: this header is the VF-side firmware/command ABI surface. It defines the descriptor payloads used by VF control code elsewhere and mirrors PF concepts like queue/vector mapping and hardware resource discovery.

Risks: these are raw wire-format structures; bit assignments in `tqp_type_and_id`, `msixcap_localid_*`, and queue state flags must exactly match firmware. The header exposes no policy or validation on its own.

Study notes: compare with PF-side command and mailbox structures conceptually: VF commands handle device-local resource setup, while PF mailbox in this subset handles privileged operations the VF cannot do directly.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.c`
Purpose: VF devlink support for firmware-version reporting and devlink reload-based driver reinit.

Important symbols/configuration: `hclgevf_devlink_info_get`, reload callbacks `hclgevf_devlink_reload_down` and `hclgevf_devlink_reload_up`, the `hclgevf_devlink_ops` table, and lifecycle helpers `hclgevf_devlink_init`/`hclgevf_devlink_uninit`.

Dependencies: Linux devlink API, VF core state from `hclgevf_main.h` via the paired header, and NIC client reset-notify callbacks on `hdev->nic_client->ops`.

Integration role: exposes a minimal management plane for the VF. The reload flow maps devlink reinit to the NIC client’s `DOWN/UNINIT` then `INIT/UP` reset notifications under `rtnl_lock`.

Risks: reload is refused during `HCLGEVF_STATE_RST_HANDLING`, but otherwise assumes the NIC client supports the reset-notify sequencing used here. `devlink_register` return value is ignored in init. Only `DEVLINK_RELOAD_ACTION_DRIVER_REINIT` is supported.

Study notes: version formatting extracts four bytes from `fw_version` with HNAE3 bitfield helpers. The init path stores `hdev` in a private wrapper rather than embedding devlink in the main VF struct directly.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.h`
Purpose: tiny VF devlink header carrying the private wrapper and init/uninit prototypes.

Important symbols/configuration: `struct hclgevf_devlink_priv`, `hclgevf_devlink_init`, `hclgevf_devlink_uninit`.

Dependencies: `hclgevf_main.h` for `struct hclgevf_dev`.

Integration role: provides the only visible interface for VF devlink lifecycle management in this subset.

Risks: trivial itself; correctness depends on callers pairing init/uninit and on `hdev->devlink` ownership discipline.

Study notes: the private struct is intentionally minimal, just enough for `devlink_priv()` to recover `hdev`.
