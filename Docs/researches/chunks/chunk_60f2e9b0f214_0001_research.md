# Chunk Research: chunk_60f2e9b0f214_0001

Source path: `sources/linux/include/linux/bnge/hsi.h`
Line range: 1-5194

## Scope

This chunk is the opening 5,194 lines of Broadcom's generated BNGE HSI/HWRM interface header. It opens the `_BNGE_HSI_H_` include guard, declares common HWRM request/response headers, TLV envelope metadata, command numbers, return codes, completion formats, asynchronous event formats, and many request/response structs for function, resource, backing-store, PTP, doorbell pacing, and port PHY/MAC configuration.

The content is declaration-only. It defines C struct layouts and preprocessor constants that encode the firmware ABI between the BNGE driver and Broadcom device firmware. There are no functions, variables, or executable statements in this chunk.

## APIs and Constants

- Common transport API:
  - `struct hwrm_cmd_hdr`, `struct hwrm_resp_hdr`, `struct input`, and `struct output` define the canonical HWRM request and response prefixes: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, `resp_addr`, `error_code`, and `resp_len`.
  - `struct hwrm_short_input` defines the short-command indirection format with `SHORT_REQ_SIGNATURE_SHORT_CMD`, target selectors, request size, and DMA request address.
  - `struct tlv` plus `CMD_DISCR_TLV_ENCAP` and `TLV_TYPE_*` constants define optional TLV encapsulation, including HWRM request/response, RoCE congestion-control TLVs, and Engine CKV cryptographic TLVs.

- Command and status namespace:
  - `struct cmd_nums` contains the `HWRM_*` request-number namespace, covering base version/query commands, function and VF lifecycle commands, port/queue/VNIC/ring/stat commands, CFA/TFC/TF flow commands, engine/crypto commands, manufacturing/debug commands, and NVM commands through `HWRM_LAST`.
  - `struct ret_codes` defines firmware return values from success through parameter/resource/security/TLV errors, busy/locked states, `HWRM_ERR_CODE_TLV_ENCAPSULATED_RESPONSE`, unknown error, and unsupported command.
  - `struct hwrm_err_output` carries generic error response metadata plus `cmd_err` and `valid`.
  - Global constants define maximum request/response lengths, hash sizes, response valid key, special target IDs, and the HWRM interface version `1.15.1.1`.

- Version and completion records:
  - `hwrm_ver_get_input/output` query HWRM, management, net control, and RoCE firmware versions; device capability flags; chip identity; request/response sizing; timeout limits; and PSP/RoCE capacity values.
  - `eject_cmpl`, `hwrm_cmpl`, `hwrm_fwd_req_cmpl`, and `hwrm_fwd_resp_cmpl` define completion queue records for stat ejection, normal HWRM completion, forwarded requests, and forwarded responses.

- Asynchronous event records:
  - `hwrm_async_event_cmpl` defines the generic async event layout and the event-id namespace for link, reset, error recovery, VF/PF, flow aging, EEM, deferred response, PTP/PHC/PPS, debug-buffer, doorbell, context, UDCC, host coredump, and HWRM error events.
  - Specialized 16-byte event structs decode selected `event_data1`/`event_data2` fields, including link status, port connection policy, link-speed config changes, reset notifications, error recovery, ring monitor, VF config change, default VNIC allocation/free, hardware flow aging, EEM cache flush, deferred responses, echo requests, PHC/PPS timestamping, debug-buffer production, generic HWRM errors, and error-report subtypes such as pause storm, invalid signal, NVM, doorbell drop threshold, thermal, and dual-data-rate unsupported.

- Function and VF management:
  - `hwrm_func_reset`, `hwrm_func_getfid`, `hwrm_func_vf_alloc/free/cfg`, `hwrm_func_qcaps/qcfg/cfg`, `hwrm_func_qstats/qstats_ext/clr_stats`, `hwrm_func_vf_resc_free`, `hwrm_func_drv_rgtr/unrgtr/qver`, and `hwrm_func_drv_if_change` structs define request/response ABIs for function identity, reset scope, SR-IOV VF allocation, VF and PF resource sizing, driver registration/version negotiation, statistics, and interface up/down notification.
  - Capability/configuration structs expose many device feature flags: DCBX/LLDP agents, short commands, flow handles, CFA/EEM/TruFlow, secure boot/SOC, RoCE counters, hot/fast reset, PTP/PPS/PTM, KTLS/QUIC, doorbell pacing/recovery, generic stats, SynCE, hardware LAG, on-chip context, enhanced VF scale, TFC NIC flows, peer mmap, timed transmit, host coredump, and RoCE VF resource management.
  - `hwrm_func_cfg_cmd_err` enumerates command-specific failure reasons for resource updates, bandwidth application, EVB, asset tests, RDMA SR-IOV, KTLS/QUIC contexts, KDNET mode, and scheduler queue configuration.

- Resource and backing-store configuration:
  - `hwrm_func_resource_qcaps` and `hwrm_func_vf_resource_cfg` describe min/max resource reservations for VFs, MSI-X, RSS/COS, completion/TX/RX rings, L2 contexts, VNICs, stat contexts, hardware ring groups, scheduler inputs, KTLS contexts, and QUIC contexts.
  - `hwrm_func_backing_store_qcaps` and `hwrm_func_backing_store_cfg` define the original backing-store ABI for QP, SRQ, CQ, VNIC, stats, TQM SP/FP rings, MRAV, TIM, TKC/RKC, and fast QPMD contexts. The large v1 config request carries page-table level/page-size selectors, page-directory DMA addresses, entry counts, and entry sizes for each context class.
  - `struct tqm_fp_ring_cfg` models one TQM fast-path ring backing-store descriptor.
  - The v2 backing-store API (`hwrm_func_backing_store_cfg_v2`, `qcfg_v2`, and `qcaps_v2`) generalizes backing-store setup by type/instance with page directory, entry count, entry size, page size/PBL level, split-entry descriptors, and optional next backing-store offset. It covers context types, shadow doorbells, table scopes, XID partitions, trace buffers, TTX pacing rings, MR/AV/SQ/IQM, and MPC traces.
  - Split-entry helper structs (`qpc_split_entries`, `srq_split_entries`, `cq_split_entries`, `vnic_split_entries`, `mrav_split_entries`, `ts_split_entries`, `ck_split_entries`, `mr_split_entries`, `av_split_entries`, and `sq_split_entries`) define typed interpretations for the v2 `split_entry_*` fields.

- Error recovery, time sync, key contexts, and pacing:
  - `hwrm_error_recovery_qcfg` returns firmware health, heartbeat, reset, bailout, and recovery register locations, masks, delays, and polling periods.
  - `hwrm_func_echo_response` provides the response to firmware echo async events.
  - `hwrm_func_ptp_pin_qcfg/cfg`, `hwrm_func_ptp_cfg`, `hwrm_func_ptp_ts_query`, and `hwrm_func_ptp_ext_cfg/qcfg` cover PTP pin capability/configuration, frequency/phase/time adjustment, PPS/PTM timestamp query, and PHC master/secondary failover.
  - `hwrm_func_ttx_pacing_rate_prof_query` and `hwrm_func_ttx_pacing_rate_query` expose timed-transmit pacing profiles and profile rate tables.
  - `hwrm_func_key_ctx_alloc/free` allocate and free TX/RX KTLS and QUIC key-context partitions and optional host DMA buffers.
  - `hwrm_func_dbr_pacing_qcfg` returns doorbell pacing status, FIFO register locations, watermark/fifo-room masks, NQ event state, throttling arm register data, primary NQ, and pacing threshold.

- Port PHY and partial MAC configuration:
  - `hwrm_port_phy_cfg` configures PHY reset, force, autoneg restart, EEE, FEC variants, force-link-down, link training, precoding, auto/forced speeds including PAM4 and speed2 encodings, pause, loopback, wirespeed, preemphasis, and LPI timer.
  - `hwrm_port_phy_qcfg` reports link state, autoneg state, speed/duplex/pause, module status, PHY type, media/transceiver package, EEE, partner advertisements, FEC support/enabled state, vendor strings, PAM4 support, link-down reasons, speed2 masks, active lanes, and validity.
  - The chunk begins `hwrm_port_mac_cfg_input` and includes flags/enables for link-matched MAC settings, VLAN/tunnel/DSCP priority-to-COS mapping, PTP RX/TX timestamp capture, OOB WOL, one-step TX timestamping, all-packet RX timestamping, IPG, MAC loopback, COS field selection, PTP frequency adjustment, and PTP load control. The struct continues beyond this chunk.

## Control Flow

There is no runtime control flow in this header. The only compile-time control flow visible here is the top-level `_BNGE_HSI_H_` include guard, which opens in this chunk and closes later in the file.

The protocol flow implied by the layouts is consistent across commands:

- A driver fills a command-specific `*_input` struct beginning with the common HWRM request prefix and sets `req_type` to one of the `HWRM_*` constants.
- Optional `flags` fields request boolean actions, while `enables` fields identify which optional input fields firmware should consume.
- Firmware writes a command-specific `*_output` struct beginning with the common response prefix, sets an `error_code`, response length, payload fields, and usually a final `valid` byte.
- Longer-running or unsolicited firmware events arrive through completion records, particularly `hwrm_async_event_cmpl` and its specialized layouts.
- Forwarded request/response completions use DMA buffer address fields and valid bits to route HWRM traffic between functions.

## State and Data Model

The state modeled here is firmware/device state, not locally owned software state. The structs are the ABI representation of:

- HWRM command identity, sequencing, target routing, response DMA addresses, and completion rings.
- Firmware and device capability state: version numbers, chip identity, feature flags, request/response size limits, timeout values, and maximum supported resource counts.
- Function/PF/VF configuration state: FIDs, PCI IDs, default MAC/VLAN/IP, MTU/MRU, VNIC IDs, ring and context counts, scheduler queues, bandwidth encodings, EVB mode, KDNET, LAG, RoCE per-VF caps, key-context partitions, and PCIe link/compliance data.
- Statistics and event state: packet/byte counters, TPA counters, async event IDs, timestamps, reset/error details, debug trace producer offsets, and doorbell pacing registers.
- DMA-backed context memory: page-directory addresses, page sizes, PBL levels, entry sizes, entry counts, split resource counts, and initialization offsets/values for backing-store types.
- Port/link state: PHY speed masks and forced speeds, autoneg/duplex/pause, EEE, FEC, loopback, module status, transceiver metadata, link-down reasons, PTP pin/time configuration, and partial MAC timestamp/COS/WOL settings.

Field types are Linux fixed-width/endian typedefs such as `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, `__s32`, and `u8`. Numeric constants are hardware/firmware encodings and should be treated as ABI values.

## Dependencies

- The header depends on Linux integer and endian typedefs being available before or through its include context: `u8`, `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, and `__s32`.
- It is generated from Broadcom HSI/HWRM firmware definitions. Consumers must match the firmware interface version and struct sizes expected by device firmware.
- Request and response structs depend on the command-number namespace in `struct cmd_nums` and the return-code namespace in `struct ret_codes`.
- Many structures depend semantically on DMA allocation and address handling outside this chunk: response buffers, short-command request buffers, forwarded request/response buffers, backing-store page directories, and key-context host DMA buffers.
- Port, PHY, PTP, doorbell, and error-recovery structs depend on driver code that knows how to interpret register address-space encodings, masks, shifts, and device-specific resource ownership.
- The chunk declares only ABI layouts; actual initialization, endian conversion, mailbox submission, completion polling, event dispatch, and error handling live in other BNGE driver source files.

## Risks

- This is an automatically generated ABI header. Manual edits to field order, field sizes, numeric constants, or reserved padding can break firmware communication even when C compilation still succeeds.
- Many macros are global and have broad names such as `HWRM_LAST`, `CMPL_V`, `TLV_FLAGS_MORE`, `FUNC_*`, and `PORT_*`; include ordering or macro reuse can cause namespace collisions.
- Struct layouts are layout-sensitive firmware contracts. Consumers must not assume host-endian values or native integer alignment semantics beyond the declared Linux endian types and generated sizes.
- The `valid` byte convention is critical for responses and completions; reading payload fields before firmware marks them valid can expose stale DMA data.
- `flags` and `enables` have different semantics. Setting a value field without its corresponding enable bit, or setting contradictory enable/disable flags, can produce firmware rejection or undefined device configuration.
- Many fields encode bit ranges with `*_MASK` and `*_SFT` constants. Incorrect masking/shifting can corrupt adjacent configuration bits, especially for packed bandwidth, register-address-space, page-size/PBL-level, COS-selection, and speed fields.
- DMA addresses in `resp_addr`, `req_addr`, forwarded buffers, backing-store page directories, and key-context buffers must be valid for the device and sized consistently with the advertised entry counts and page-table levels.
- Error-recovery and doorbell-pacing outputs expose register address-space encodings; using them with the wrong BAR/GRC/PCI config access path can poll or write the wrong device state.
- The chunk boundary splits `struct hwrm_port_mac_cfg_input`; this range alone is not a complete C translation unit fragment after line 5194.

## Unresolved Cross-Chunk References

- `_BNGE_HSI_H_` is opened in this chunk and closes later in `hsi.h`.
- `struct hwrm_port_mac_cfg_input` begins at line 5121 and is incomplete at line 5194. Its remaining PTP fields, closing brace, output struct, command errors, and subsequent port MAC query/configuration definitions are in the next chunk.
- Command numbers visible in `struct cmd_nums` reference many request/response structs that are not yet declared by line 5194, including later queue, VNIC, ring, CFA, TF/TFC, NVM, debug, management-filter, and other port commands.
- Async event IDs in `hwrm_async_event_cmpl` include event types whose specialized structs are not present in this chunk, such as doorbell pacing NQ updates, context errors, UDCC session changes, host coredump, PSP key rotation, and firmware trace message details.
- Backing-store v2 type lists include table-scope, shadow doorbell, XID partition, trace, MR/AV/SQ/IQM, and MPC resources whose full management commands appear outside this range.
- The actual BNGE mailbox submission path, completion parser, async event dispatcher, DMA allocation code, and HWRM endian conversion helpers are outside this header chunk and must be consulted to validate how these ABI structs are used.
