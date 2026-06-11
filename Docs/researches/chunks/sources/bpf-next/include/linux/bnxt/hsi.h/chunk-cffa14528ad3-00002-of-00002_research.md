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
