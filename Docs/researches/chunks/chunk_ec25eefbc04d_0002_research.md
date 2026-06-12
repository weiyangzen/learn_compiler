# Chunk Research: chunk_ec25eefbc04d_0002

Source path: `sources/linux/include/linux/bnge/hsi.h`
Line range: 5195-12030

## Scope

This chunk is a large middle slice of the Broadcom NetXtreme-E HWRM hardware/software interface header. It is almost entirely ABI data: packed-looking C structs, fixed-width fields, and associated `#define` constants for command flags, enables, enum values, bit masks, error codes, and response validity markers. There are no functions, inline helpers, executable statements, loops, or local storage objects in this range.

The slice starts inside the tail of `hwrm_port_mac_cfg_input` from the previous chunk, then defines `hwrm_port_mac_cfg_output`. It continues through port statistics, PHY access, LED control, FDR statistics, queue/DCB controls, VNIC/RSS/TPA setup, ring allocation, CFA filters, tunnel destination port management, statistics contexts, PCIe/generic/RoCE statistics, firmware reset/state/structured-data/IPC/livepatch/sync/security commands, forwarded-response commands, monitor/debug/coredump commands, WOL filters, and the beginning of the NVM management/update command family. The requested range ends inside `hwrm_nvm_install_update_output`; the rest of that response and its command-error struct are after this chunk.

## APIs And Data Defined

- HWRM command structs follow a repeated request/response ABI shape. Requests usually begin with `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; responses usually begin with `error_code`, `req_type`, `seq_id`, `resp_len`, and end with `valid`.
- Port and MAC/PHY APIs cover `hwrm_port_mac_cfg_output`, `hwrm_port_mac_ptp_qcfg_*`, port TX/RX stats buffers, extended/PFC/loopback/ECN stats, stats clear commands, timestamp query, PHY capability query, PHY I2C/MDIO read/write commands, LED config/query/capability commands, FDR statistics, and MAC loopback capabilities.
- Queue/DCB APIs define port queue discovery and configuration, PFC enablement, priority-to-CoS mapping, CoS-to-bandwidth ETS/SP parameters, DSCP capabilities and DSCP-to-priority mapping, and PFC watchdog timeout configuration/query.
- VNIC APIs include allocation, update, free, config, capabilities, TPA/GRO/RSC config/query, RSS config/query and RSS CoS load-balance context allocation/free, plus placement-mode configuration.
- Ring APIs include ring allocation/free/reset, completion/NQ interrupt aggregation capability/query/config, and ring-group allocation/free.
- CFA/tunnel APIs include L2 filter allocation/free/config, RX mask configuration, tunnel filter allocation/free, ntuple filter output/config/free definitions, and tunnel destination port allocation/free. Flow-id special constants include `DEFAULT_FLOW_ID`, `ROCEV1_FLOW_ID`, `ROCEV2_FLOW_ID`, and `ROCEV2_CNP_FLOW_ID`.
- Statistics APIs define context hardware stats, extended context stats, engine stats, stat context allocation/free/query/clear commands, PCIe stats buffers including a v2 layout, generic stats, doorbell error stats, and RoCE base/extended stats buffers.
- Firmware APIs include reset/status, set/get time, structured data headers and payload formats for DCBX, LLDP, RSS v2, power information, peer mmap, MSI-X-per-VF, debug token claims, structured-data set/get commands, IPC message/mailbox commands, ECN config/query, health check, livepatch query/apply, sync, firmware state quiesce/unquiesce/backup/restore, and secure configuration.
- Forwarding APIs define `hwrm_exec_fwd_resp_*`, `hwrm_reject_fwd_resp_*`, `hwrm_fwd_resp_*`, and `hwrm_fwd_async_event_cmpl_*`, carrying encapsulated requests/responses/events between HWRM targets.
- Monitor/debug/WOL/NVM APIs include temperature, regulator power, core frequency, power/PAX histograms, WOL filter allocation/free/query/reason commands, debug capability/config/crashdump medium/coredump list/initiate/retrieve commands, and NVM raw read/write/dump, directory, write/modify/find/erase/dev-info/mod-dir-entry/verify/install-update commands.

Important structured data families:

- `tx_port_stats`, `rx_port_stats`, `tx_port_stats_ext`, `rx_port_stats_ext`, `port_lpbk_stats`, `port_stats_ecn`, and `port_stats_ext_pfc_adv` are DMA/stat buffer layouts rather than direct HWRM response payloads.
- `ctx_hw_stats`, `ctx_hw_stats_ext`, `ctx_eng_stats`, `pcie_ctx_hw_stats`, `pcie_ctx_hw_stats_v2`, `generic_sw_hw_stats`, `stat_query_roce_stats_data`, and `stat_query_roce_stats_ext_data` are larger statistics payloads returned directly or via host DMA buffers.
- `hwrm_struct_hdr` plus `hwrm_struct_data_*` records form a second-level structured-data ABI used by `hwrm_fw_set_structured_data_*` and `hwrm_fw_get_structured_data_*`.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is encoded by request/response pairing and by resource lifecycle conventions:

1. Drivers allocate or query a resource with a request struct, passing a DMA response address or data-buffer address where required.
2. Firmware fills the matching output struct and sets `valid`; callers inspect `error_code`, `resp_len`, command-specific result fields, and optional command-error payloads.
3. Allocated resources such as VNICs, rings, ring groups, L2/tunnel/ntuple filters, RSS contexts, stat contexts, tunnel destination ports, WOL filters, and NVM directory items are later updated, queried, reset, cleared, or freed using their returned IDs.
4. For stats and large data commands, callers supply host DMA buffers and explicit size fields such as `tx_stat_size`, `rx_stat_size`, `pcie_stat_size`, `generic_stat_size`, `roce_stat_size`, `data_len`, or WOL pattern buffer sizes.
5. Firmware-management commands often use multi-step control flows outside this file: query capabilities/status, initiate reset/sync/livepatch/state backup, poll completion/status bits, and then continue or recover.

The chunk therefore contributes ABI contracts to many driver control paths but does not itself sequence them.

## State And Data Effects

- Port/MAC/PHY state affected by consumers includes MTU/MRU reporting, PTP timestamp register access details, loopback capability/state, PHY speed/EEE/PAM4 capability data, PHY EEPROM/register access through I2C/MDIO, LED modes, FDR collection windows, and hardware port counters.
- Queue/DCB state includes queue service profiles, default queue lengths, PFC and PFC watchdog enable bits, priority-to-CoS maps, CoS min/max bandwidth, ETS/SP TSA assignment, bandwidth weights, DSCP-to-priority maps, and watchdog timeouts.
- VNIC/ring state includes VNIC handles, default/target ring IDs, RSS tables and hash keys, TPA/GRO/RSC aggregation policy, placement thresholds, RSS load-balance contexts, hardware rings, completion coalescing, NQ behavior, ring groups, and statistics context binding.
- CFA/tunnel state includes packet filter tables, multicast/VLAN receive masks, L2/tunnel/ntuple filter IDs, flow IDs, tunnel destination port IDs, dynamic UPAR usage, mirror VNICs, destination FIDs/rings/VNICs, and optional meter IDs.
- Stats state includes counter snapshots, optional clear-on-read behavior through `COUNTER_MASK` flags, stat context allocation/free state, RoCE and PCIe DMA stats buffers, and doorbell error counters.
- Firmware and debug state includes firmware reset status, wall-clock time, structured DCBX/LLDP/RSS/power/peer-map data, IPC messages, firmware ECN, boot health bits, livepatch active/install versions, NVM/firmware sync status, quiesce/backup/restore status, secure access controls, forwarded HWRM traffic, temperature/power/frequency telemetry, histograms, crashdump/coredump configuration, and debug token claim data.
- NVM state includes raw flash access, directory entries, firmware package writes/modifications, item erase/modification, install/verify results, device/firmware version reporting, security SoC NVM selection, batching, defragmentation permission, and reset requirements.

All multi-byte fields use Linux endian typedefs (`__le16`, `__le32`, `__le64`, `__be16`) or signed fixed-width types. Correct endian conversion is part of the ABI contract for every consumer.

## Dependencies

- The file depends on Linux fixed-width and endian typedefs such as `u8`, `char`, `__s32`, `__s64`, `__le16`, `__le32`, `__le64`, and `__be16`.
- HWRM command dispatch code outside this chunk must know command IDs for each `req_type`, allocate coherent DMA buffers, populate `resp_addr`, poll or wait for completions, and validate the terminal `valid` byte.
- Resource IDs exchanged here depend on allocation commands from this and neighboring chunks: `port_id`, `vnic_id`, `ring_id`, `logical_ring_id`, `ring_group_id`, `stat_ctx_id`, `rss_ctx_idx`, `rss_cos_lb_ctx_id`, `l2_filter_id`, `tunnel_filter_id`, `ntuple_filter_id`, `tunnel_dst_port_id`, `wol_filter_id`, and NVM `dir_idx`.
- Stats query commands depend on host buffers whose layout is defined by separate structs in this same chunk; the caller must pair each size/address field with the right payload struct.
- Structured-data commands depend on `hwrm_struct_hdr` and the matching `STRUCT_HDR_STRUCT_ID_*` constants to parse or compose a buffer of one or more typed records.
- Firmware reset, sync, state backup/restore, livepatch, secure config, debug, coredump, and NVM commands depend on firmware privilege, current device state, resource locks, and command-specific error-code payloads.
- The header is an ABI mirror of firmware/hardware definitions; consumers elsewhere in the driver must remain synchronized with the exact layout, size comments, and command-specific bit definitions.

## Risks And Invariants

- Layout is the primary invariant. Field order, width, padding arrays, endian annotations, and the final `valid` byte must match firmware exactly; even a small edit can corrupt every subsequent field.
- Request/response size comments are not enforced locally. Any generator or manual change must keep comments, struct layout, DMA buffer sizes, and firmware expectations aligned.
- Many flags use masks and shifts in packed fields. Callers must preserve unrelated bits, apply shifts correctly, and distinguish enum values from already-shifted field encodings.
- Several APIs use repeated per-priority, per-CoS, per-queue, or per-LED fields instead of arrays. Copy/paste mistakes can silently configure the wrong priority, CoS queue, LED, or bandwidth entry.
- Large stats buffers are append-only ABI surfaces in practice. Reordering counters or using the wrong versioned struct, especially `pcie_ctx_hw_stats` versus `pcie_ctx_hw_stats_v2`, would mislabel telemetry.
- DMA-address fields such as stat buffers, RSS tables, NVM data buffers, WOL pattern buffers, structured-data buffers, backup/restore page directories, coredump buffers, and livepatch payloads require valid DMA mapping, size validation, and lifetime management outside this header.
- Resource lifecycle is distributed. Losing a returned ID, freeing with the wrong type, or configuring a stale ID can leak firmware resources or retarget traffic.
- Error code namespaces are command-specific and sometimes share numeric values with different names. Generic error handling must not assume one command's `*_CMD_ERR_CODE_*` meanings apply to another.
- Boundary risk at the start: line 5195 is inside `hwrm_port_mac_cfg_input`; this chunk only sees the tail fields for PTP frequency/phase adjustment and the following output struct.
- Boundary risk at the end: line 12030 is inside `hwrm_nvm_install_update_output`, before `problem_item`, `reset_required`, padding, `valid`, and `hwrm_nvm_install_update_cmd_err`.

## Unresolved Cross-Chunk References

- The beginning of `hwrm_port_mac_cfg_input` and its flags/enables before line 5195 are outside this chunk.
- The continuation of `hwrm_nvm_install_update_output` after line 12030 and the following `hwrm_nvm_install_update_cmd_err` are outside this chunk.
- Command opcode definitions for `req_type` are not in this range; the chunk only defines payload layouts and associated field constants.
- Consumer-side HWRM transport, locking, completion handling, DMA mapping, endian conversion, and timeout policy are outside this header slice.
- Other chunks define earlier and later HWRM command families, so resource IDs and shared constants may be produced or consumed by APIs not visible here.
- Firmware documentation or generator input is needed to validate whether every reserved field, duplicate numeric value, result code, and size annotation is intentional.
