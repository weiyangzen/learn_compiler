## `sources/bpf-next/include/linux/bnge/hsi.h`

This chunk is a generated-style hardware/software interface header for BNGE HWRM command payloads. It defines packed-on-wire C structs and bit constants for port, PHY, queue, VNIC, ring, filter, statistics, firmware, debug, monitor, WoL, and NVM operations. The file is ABI-sensitive: the comments record exact struct sizes in bits/bytes, and fields use fixed-width endian types such as `__le16`, `__le32`, `__le64`, and occasionally `__be16`.

Important symbol groups visible here:

- Port/MAC/PTP/statistics:
  - `hwrm_port_mac_cfg_output`, `hwrm_port_mac_ptp_qcfg_*`, `hwrm_port_ts_query_*`.
  - `tx_port_stats`, `rx_port_stats`, extended stats, loopback stats, ECN stats, PFC advanced stats.
  - Query/clear commands pass DMA host addresses such as `tx_stat_host_addr`, `rx_stat_host_addr`, `ecn_stat_host_addr`.
- PHY, LED, and link capabilities:
  - `hwrm_port_phy_qcaps_*` exposes supported speeds, EEE, loopback, PFC, pause, bank addressing, advanced PFC stats, and newer `supported_speeds2_*` up to 800G PAM4.
  - I2C/MDIO access structs expose direct PHY/module register access.
  - LED config/query/capability structs support up to four LEDs with state, color, blink timing, type, and group IDs.
- Queue/QoS/DCB:
  - `hwrm_queue_qportcfg_*`, `hwrm_queue_qcfg_*`, `hwrm_queue_cfg_*`.
  - PFC enable/watchdog, priority-to-CoS, CoS-to-bandwidth, DSCP-to-priority, and PFC watchdog timeout commands.
  - Bandwidth fields use dense bit packing for value, scale, and unit; callers must use masks/shifts rather than treating them as plain integers.
- VNIC and RSS:
  - `hwrm_vnic_alloc/update/free/cfg/qcaps`.
  - TPA/GRO controls in `hwrm_vnic_tpa_cfg_*`.
  - RSS config/query includes hash type bits, hash mode flags, ring selection modes, RSS context IDs, DMA table addresses, and a 10-word hash key.
- Rings:
  - `hwrm_ring_alloc/free/reset`, completion aggregation query/config, ring group alloc/free.
  - Ring allocation depends on page table DMA address, ring type, page size/depth, completion ring IDs, queue IDs, interrupt mode, stat context ID, arbitration config, and optional bandwidth/rate-profile settings.
- CFA filters and tunnel ports:
  - L2 filter alloc/free/cfg, RX mask setup, tunnel filter alloc/free, ntuple filter output/cfg/free, tunnel destination port alloc/free.
  - Flow ID constants include `DEFAULT_FLOW_ID`, `ROCEV1_FLOW_ID`, `ROCEV2_FLOW_ID`, and `ROCEV2_CNP_FLOW_ID`.
  - Filter outputs encode `flow_id` value/type/direction with masks.
- Statistics contexts:
  - `ctx_hw_stats`, `ctx_hw_stats_ext`, `ctx_eng_stats`.
  - `hwrm_stat_ctx_alloc/free/query`, extended query, engine query, clear stats.
  - PCIe, generic, DB error, and RoCE stats use DMA-backed buffers or inline outputs.
- Firmware management:
  - Reset/status/time, structured data set/get, IPC, ECN config, health check, livepatch, sync, quiesce/unquiesce, backup/restore, secure config, forwarded response wrappers.
  - `hwrm_struct_hdr` plus `hwrm_struct_data_*` define structured payload formats for DCBX, LLDP, RSS v2, peer mmap, MSI-X-per-VF, debug-token claims, and power information.
- Debug/monitoring:
  - Debug capability/config, crashdump medium config, coredump list/initiate/retrieve, coredump segment/data headers.
  - Temperature, regulator power, core frequency, power histogram, and PAX histogram monitoring commands.
- WoL and NVM:
  - WoL filter alloc/free/qcfg and WoL wake reason query.
  - NVM raw write/read/dump, directory listing/info, write/modify/find/erase/mod-dir-entry, verify/install update, and device info.
  - NVM command error enums are extensive and security-sensitive.

Dependencies visible in this chunk are Linux fixed-width endian aliases (`__le*`, `__be16`, `__s32`, `__s64`, `u8`, `char`) and HWRM conventions: every command struct generally begins with `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; every response generally begins with `error_code`, `req_type`, `seq_id`, `resp_len`, and ends with `valid`.

Integration role: this header is the contract between BNGE driver code and firmware/hardware. Driver command builders will populate these structs, set `enables` bits for valid optional fields, set flag bitfields, pass DMA addresses for larger data, submit HWRM messages, and decode response fields only after checking completion/error/`valid`.

Risks and footguns:

- ABI layout is critical. Reordering fields, changing types, or altering padding arrays would break firmware communication.
- Endianness must be explicit. Multi-byte fields are little-endian except visible big-endian network-oriented fields like `__be16 protocol_id` and `__be16 tunnel_dst_port_val`.
- Many fields are bit-packed. Use provided masks/shifts and enum values; direct numeric interpretation can silently misconfigure bandwidth, path, page size, flow ID, backup/restore levels, etc.
- `enables` fields gate optional payload fields. Setting a value without the matching enable bit may be ignored; setting an enable bit with stale data may change hardware state.
- DMA address/size pairs require correct allocation, alignment, lifetime, and firmware-visible endian representation.
- Several command error enums contain non-contiguous or aliased values, e.g. `FW_SYNC_CMD_ERR_CODE_INVALID_CRID` and `NO_WORKSPACE_MEM` both use `0x2`.
- Generated names include repeated per-queue/per-LED/per-priority fields. Manual edits are error-prone and should be avoided unless regenerating from the source spec.

Study notes: read this chunk as a protocol schema, not ordinary application code. The main pattern is `hwrm_<domain>_<operation>_{input,output}` plus optional `*_cmd_err` structs. The strongest landmarks are domain prefixes: `PORT_*`, `QUEUE_*`, `VNIC_*`, `RING_*`, `CFA_*`, `STAT_*`, `FW_*`, `DBG_*`, `NVM_*`. For driver work, first identify the command family, then inspect required IDs, `flags`, `enables`, DMA buffer fields, and response validity/error handling.
