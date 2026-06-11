# Research: sources/bpf-next/include/linux/bnxt/hsi.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/include/linux/bnxt/hsi.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/include/linux/bnxt/hsi.h/chunk-cffa14528ad3-00001-of-00002_research.md` |
| 2 | 262144-482865 | `Docs/researches/chunks/sources/bpf-next/include/linux/bnxt/hsi.h/chunk-cffa14528ad3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cffa14528ad3-00001-of-00002`

## `sources/bpf-next/include/linux/bnxt/hsi.h`

**Purpose:** Auto-generated Broadcom NetXtreme-C/E HWRM hardware/software interface header. This chunk defines firmware command IDs, request/response wire layouts, completion records, async event formats, capability/configuration structures, and port/statistics ABI records used by the `bnxt` family driver.

**Important symbols/configuration:** The file starts with common HWRM message envelopes: `struct hwrm_cmd_hdr`, `struct hwrm_resp_hdr`, generic `input`/`output`, `struct hwrm_short_input`, and TLV support via `struct tlv`, `CMD_DISCR_TLV_ENCAP`, and `TLV_TYPE_*`. `struct cmd_nums` is the central command-number registry, with visible commands spanning versioning, function management, rings, VNICs, queues, CFA/flow, firmware/NVM/debug, Truflow/TFC, manufacturing, PTP, and port/PHY operations. `struct ret_codes` defines firmware return codes including success, parameter/resource errors, busy/locked states, TLV encapsulated responses, unknown error, and command-not-supported.

The visible HWRM interface version is `HWRM_VERSION_STR "1.10.3.151"` with `HWRM_MAX_REQ_LEN 128` and `HWRM_MAX_RESP_LEN 704`. Version probing is represented by `hwrm_ver_get_input/output`, whose output advertises firmware versions, chip identity, request/response limits, and feature bits such as short command support, secure boot/SOC capability, flow-aging, TFLIB/Truflow, debug token support, and extended version availability.

Completion and event ABI records include `eject_cmpl`, `hwrm_cmpl`, forwarded request/response completions, generic `hwrm_async_event_cmpl`, and many specialized async event overlays. Visible events cover link status, port connection policy, reset/error recovery, ring monitor messages, VF/default VNIC changes, flow aging, EEM flush, deferred response, echo request, PHC/PPS timestamping, debug buffer producer notifications, and HWRM/error-report variants.

Function-management structures dominate the middle of the chunk: reset/get FID/VF alloc/free/config, function query/config/statistics, driver register/unregister/query, resource capabilities/configuration, backing-store capabilities/configuration, error recovery query, echo response, PTP pin/config/time queries, DBR pacing query, and driver interface change. These use `enables` masks to mark valid input fields and `flags`/`flags_ext*` masks to report capabilities or request behavior.

Backing-store support appears in both legacy and v2 forms. Legacy structures include `hwrm_func_backing_store_qcaps_input/output`, `tqm_fp_ring_cfg`, and large `hwrm_func_backing_store_cfg_input/output` records with page-directory addresses, entry counts, page-size/PBL-level encodings, and per-context backing-store types. V2 forms (`*_cfg_v2`, `*_qcfg_v2`, `*_qcaps_v2`) normalize backing-store configuration around a `type`, `instance`, `page_dir`, `num_entries`, `entry_size`, split entries, subtype counts, and optional `next_bs_offset`.

Port/PHY/MAC support begins near the end of the chunk. `hwrm_port_phy_cfg_input/output` and `hwrm_port_phy_qcfg_input/output` encode link reset/autoneg/FEC/EEE/link-training/precoding controls and report link state, speeds up to 800G, PAM4 modes, module status, PHY type/media/transceiver metadata, FEC state, link-down reasons, and extended speed masks. `hwrm_port_mac_cfg_input/output` handles MAC loopback, timestamp capture, CoS mapping, PTP frequency/phase controls, and WOL flags. `hwrm_port_mac_ptp_qcfg_output` exposes timestamp register offsets and PTP access capabilities. Port statistics structures (`tx_port_stats`, `rx_port_stats`, `tx_port_stats_ext`, partial `rx_port_stats_ext`) define DMA-written or firmware-filled counter layouts.

**Dependencies:** The header depends on Linux fixed-width/endian typedefs such as `u8`, `__le16`, `__le32`, `__le64`, `__be16`, and `__be32`. No functions are defined in this chunk; all behavior is represented as ABI structs and macros. Consumers must use little-endian conversion helpers when reading/writing most fields, with explicit big-endian fields only where marked.

**Integration role:** This is a firmware ABI contract between the Broadcom network driver and device firmware. Request structs are populated by the driver, submitted through HWRM/mailbox mechanisms, and responses/completions/events are decoded using these exact layouts and constants. The repeated `{ error_code, req_type, seq_id, resp_len, ..., valid }` response shape is a common completion pattern, while command IDs and feature flags gate which higher-level driver paths are legal.

**Risks:** The file explicitly says “DO NOT MODIFY” and is generated, so local edits risk diverging from firmware definitions. Layout compatibility is critical: field order, explicit reserved bytes, endian annotations, and size comments are ABI-significant. The code uses masks/shifts rather than C bitfields, which avoids compiler bitfield layout ambiguity but requires careful masking and endian conversion by callers. Many request fields are only valid when corresponding `enables` bits are set; forgetting those bits can silently change command meaning. The chunk is partial and stops inside `rx_port_stats_ext`, so later structures or closing declarations are not visible here.

**Study notes:** For compiler/ABI study, this file is a dense example of generated C as binary protocol schema: fixed-size structs, explicit padding, integer-endian types, enum-like macros, and mask/shift definitions in place of bitfields. The most useful reading path is: common headers and return codes first, `cmd_nums` second, then a representative command family such as `hwrm_func_qcaps/qcfg/cfg`, then completion/event overlays, then large DMA-backed statistics/backing-store layouts.

### Chunk 2: `chunk-cffa14528ad3-00002-of-00002`

## `sources/bpf-next/include/linux/bnxt/hsi.h`

This chunk is a generated-style hardware/software interface header for Broadcom/BNXT HWRM firmware commands. It defines packed, fixed-size request/response structs, statistics records, command-specific error payloads, and bit masks/enums used by the Linux BNXT driver to communicate with device firmware.

Important visible areas:

- Port/statistics commands: `hwrm_port_qstats_ext_*`, loopback/ECN stats, `port_lpbk_stats`, `port_stats_ecn`, timestamp query, PHY/MAC capability queries, I2C/MDIO access, LED config/query/caps, FDR stats.
- Queue/DCB commands: `hwrm_queue_*` structures for queue config, priority-to-CoS, CoS bandwidth, PFC enable/watchdog timeout, DSCP-to-priority mapping.
- VNIC commands: allocation/free/update/config/capability, TPA/GRO config/query, RSS config/query, placement modes, RSS/COS/LB context management.
- Ring commands: ring allocation/free/reset, aggregation interrupt capabilities/config, ring group allocation/free.
- CFA/filtering/tunnel flow commands: L2 filters, tunnel filters, encap/decap records, ntuple filters, advanced flow allocation/free/info/stats, VFR, EEM, tunnel destination port query/alloc/free.
- Stats contexts: `ctx_hw_stats`, `ctx_hw_stats_ext`, PCIe stats, generic software/hardware stats, stat context allocation/query/clear.
- Firmware/NVM/debug: firmware reset/status/time/structured data/livepatch/fwd response, temperature monitor, WOL filters/reason, debug read/coredump/log/ring info, NVM read/write/modify/install/variables/defrag, selftests.
- Doorbell/status ABI: `dbc_dbc`, `db_push_start`, `db_push_end`, `db_push_info`, `fw_status_reg`, `hcomm_status`, and `HCOMM_STATUS_STRUCT_LOC`.

The dominant symbols are struct names beginning with `hwrm_` and associated `#define` constants. Request structs consistently begin with `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; response structs consistently include `error_code`, `req_type`, `seq_id`, `resp_len`, and trailing `valid`. Many fields use explicit little-endian or big-endian integer types (`__le16`, `__le32`, `__le64`, `__be16`, `__be32`), making this an ABI layout header rather than ordinary in-memory logic.

Dependencies are kernel integer/endian typedefs and packing attributes such as `__packed`. The visible code assumes Linux kernel headers provide `u8`, `u32`, `u64`, `__le*`, `__be*`, and `__packed`. It also relies on exact C layout, padding fields, and documented size comments to match firmware expectations.

Integration role: this file is the contract between BNXT driver code and device firmware. Driver code will fill request structs, DMA or submit them through HWRM mechanisms, inspect response structs, and use the masks/enums to set feature bits or decode capabilities. The chunk covers many operational planes: port/PHY control, queue management, receive steering, RSS, ring allocation, flow offload, NVM updates, crashdump tooling, and firmware lifecycle operations.

Risks:

- ABI fragility: field order, sizes, endian annotations, and padding must not be changed casually.
- Bitfield-mask mistakes can silently misconfigure hardware, especially fields with mask/shift pairs and overlapping enum values.
- Several commands pass host DMA addresses and lengths; misuse can cause firmware DMA into wrong buffers.
- NVM, livepatch, firmware reset, debug direct read, and crashdump commands are operationally sensitive.
- Some repeated tunnel-type and bandwidth encoding definitions appear in many structs, raising consistency risk if one copy changes independently.
- `char` arrays such as queue names, version strings, package names, and VFR names may not be NUL-terminated unless firmware guarantees it.

Study notes:

- Treat each `hwrm_*_input` / `hwrm_*_output` pair as an individual firmware command ABI.
- For command construction, set `enables` bits only for fields intentionally supplied.
- For decoding, use the provided masks and shifts rather than hard-coded constants.
- Pay close attention to endianness: packet header fragments use network byte order while firmware command fields are mostly little-endian.
- The final doorbell/status structs are lower-level register formats, not ordinary HWRM request/response messages.
