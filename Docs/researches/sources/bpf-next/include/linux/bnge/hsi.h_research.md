# Research: sources/bpf-next/include/linux/bnge/hsi.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/include/linux/bnge/hsi.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/include/linux/bnge/hsi.h/chunk-c6c14b602ec2-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/include/linux/bnge/hsi.h/chunk-c6c14b602ec2-00002-of-00003_research.md` |
| 3 | 524288-545804 | `Docs/researches/chunks/sources/bpf-next/include/linux/bnge/hsi.h/chunk-c6c14b602ec2-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c6c14b602ec2-00001-of-00003`

## `sources/bpf-next/include/linux/bnge/hsi.h`

**Purpose:** Generated Broadcom BNGE HSI/HWRM interface header. It defines firmware command and completion ABIs: fixed-size request/response structs, little-endian wire fields, command IDs, return codes, TLV envelope metadata, async event formats, function/resource configuration commands, backing-store descriptors, PTP controls, and port PHY/MAC configuration layouts.

**Important symbols and configuration:**
- Core HWRM framing: `struct hwrm_cmd_hdr`, `struct hwrm_resp_hdr`, generic `struct input`, `struct output`, `struct hwrm_short_input`.
- TLV support: `struct tlv`, `CMD_DISCR_TLV_ENCAP`, `TLV_TYPE_*`, `TLV_FLAGS_MORE`, `TLV_FLAGS_REQUIRED`.
- Command namespace: `struct cmd_nums` contains many `HWRM_*` request IDs, including function, port, queue, CFA, firmware, manufacturing, TF/TFC, debug, and NVM commands.
- Error ABI: `struct ret_codes`, `struct hwrm_err_output`, command-specific error structs such as `hwrm_func_cfg_cmd_err`, `hwrm_port_phy_cfg_cmd_err`.
- Version constants: `HWRM_VERSION_MAJOR 1`, `HWRM_VERSION_MINOR 15`, `HWRM_VERSION_UPDATE 1`, `HWRM_VERSION_RSVD 1`, `HWRM_VERSION_STR "1.15.1.1"`.
- Completion/event formats: `hwrm_cmpl`, forwarded request/response completions, generic `hwrm_async_event_cmpl`, and specialized async event structs for link changes, reset, error recovery, VF config, PTP/PHC/PPS, debug buffer production, and error reports.
- Function management: reset, FID query, VF alloc/free/config, function capabilities/config/query/stats, driver register/unregister/query-version, buffer registration, resource caps/config.
- Backing store ABI: legacy `hwrm_func_backing_store_*` and v2 per-type config/query/caps structs, including split-entry helper structs and page-directory/PBL-level/page-size fields.
- Timing/PTP: pin query/config, PTP config/query/ext config, PPS timestamp and PHC update events.
- Port control: visible PHY config/query and start of MAC config. PHY definitions include legacy speeds plus PAM4/56G/112G encodings up to 800G.

**Dependencies:** Uses Linux fixed-width endian typedefs such as `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, `__s32`, and `u8`. This header depends on those being defined by surrounding kernel include context. No functions are defined in this chunk; it is pure ABI data declarations and preprocessor constants.

**Integration role:** Driver code can include this header to build DMA/request buffers sent to firmware and parse firmware responses/completions. The struct comments give expected ABI sizes, making field order, padding, and endian handling central to correctness. Most requests share the standard first 16-byte HWRM header fields: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, `resp_addr`.

**Risks:**
- The file is explicitly generated: local edits would be fragile and likely overwritten.
- ABI structs are not annotated with packing in the visible chunk; correctness depends on compiler/kernel ABI assumptions matching the generated layout.
- Endian fields must be converted by users; direct arithmetic/comparison on `__le*` or `__be*` fields is risky.
- Many bitfields are encoded as masks/shifts in scalar fields, not C bitfields; callers must mask and shift consistently.
- The chunk is partial and ends mid-definition in `hwrm_port_mac_cfg_input` at `PORT_MAC_CFG_REQ_PTP_LOAD_CONTROL_LAST`, so downstream MAC config details are unavailable here.

**Study notes:** Read this as a firmware contract, not normal application data modeling. Group structs by command pair: `*_input`, `*_output`, optional `*_cmd_err`. Pay attention to `valid` bytes at response tails, `resp_len`, max lengths (`HWRM_MAX_REQ_LEN`, `HWRM_MAX_RESP_LEN`), feature flags from `hwrm_ver_get_output` and `hwrm_func_qcaps_output`, and capability-gated newer flows such as backing-store v2, doorbell pacing, KTLS/QUIC key contexts, RoCE VF resources, and high-speed PHY/PAM4 support.

### Chunk 2: `chunk-c6c14b602ec2-00002-of-00003`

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

### Chunk 3: `chunk-c6c14b602ec2-00003-of-00003`

## `sources/bpf-next/include/linux/bnge/hsi.h`

This chunk is a hardware/software interface header for Broadcom/BNGE firmware commands and register/doorbell formats. It defines packed ABI-facing C structs and bit constants for HWRM NVM operations, self-tests, doorbell records, firmware status, and host communication status.

Important visible symbols include HWRM request/response structs for NVM variable access, VPD field access, NVM flush/defrag/profile operations, and self-test query/execute/IRQ flows. Most command structs share the standard HWRM envelope fields: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; responses return `error_code`, echoed request metadata, `resp_len`, and a trailing `valid` byte. DMA buffer addresses appear as `dest_data_addr`, `src_data_addr`, or `host_src_addr`.

NVM-related error detail structs include `hwrm_nvm_install_update_cmd_err`, `hwrm_nvm_flush_cmd_err`, `hwrm_nvm_get_variable_cmd_err`, `hwrm_nvm_set_variable_cmd_err`, `hwrm_nvm_defrag_cmd_err`, `hwrm_nvm_get_vpd_field_info_cmd_err`, and `hwrm_nvm_set_profile_cmd_err`. The constants document firmware-level failure causes such as anti-rollback, no space, access denied, invalid length, corrupt variable, invalid index, callback failure, and provisioning errors.

Configuration-oriented symbols include option numbers, dimensions and indexes for NVM variables/profile blocks, `FORCE_FLUSH`, `FACTORY_DEFAULT`, `VALIDATE_ONLY`, and encryption mode bits for `hwrm_nvm_set_variable_input`. The profile path currently exposes `NVM_SET_PROFILE_REQ_PROFILE_TYPE_EROCE`.

Self-test definitions expose available/offline/requested/success bitmasks for NVM, link, register, memory, PCIe SerDes, and Ethernet SerDes tests. `hwrm_selftest_qlist_output` also carries `test_name[8][32]`, a timeout, and eyescope target BER support levels from `1e8` through `1e12`.

The lower part defines ABI-relevant MMIO/doorbell and status layouts: `dbc_dbc`, `db_push_start`, `db_push_end`, `db_push_info`, `fw_status_reg`, and `hcomm_status`. These use masks/shifts for index, XID, path, type, producer index fields, debug tracing, firmware readiness/degraded/crash/recovery states, and host communication signature/version. `HCOMM_STATUS_STRUCT_LOC` is defined as `0x31001F0UL`.

Dependencies are Linux fixed-width/endian types such as `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`. The file is ABI-sensitive: field order, padding arrays, byte sizes in comments, endianness annotations, and valid-byte placement are part of the contract with firmware/hardware.

Integration role: driver code will populate these structs, DMA or MMIO them to firmware, then parse response/error structures using the constants here. The doorbell/status structs are likely used for low-level queue notification and firmware-health polling.

Risks and study notes: do not casually reorder fields, remove padding, change integer widths, or reinterpret little-endian fields as CPU-native without conversion. Bitfield constants use masks and shifts rather than C bitfields, which is appropriate for hardware ABI stability. The chunk starts mid-definition with `fine NVM...`, so that visible token is incomplete/truncated context rather than enough evidence of the original source line.
