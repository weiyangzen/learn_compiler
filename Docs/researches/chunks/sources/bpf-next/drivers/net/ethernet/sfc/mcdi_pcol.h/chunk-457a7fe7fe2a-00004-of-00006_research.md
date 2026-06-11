## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial view of a generated/ABI-style protocol header for Solarflare/Xilinx `sfc` network driver MCDI commands. This chunk defines wire-layout constants for `MC_CMD_GET_CAPABILITIES` response versions `V5` through `V12`, plus the start of `MC_CMD_V2_EXTN`.

Purpose: provide byte offsets, field lengths, bit positions (`LBN`), and bit widths for parsing firmware capability responses. Driver code using these macros must treat the response as a packed firmware ABI, not as C structs.

Important symbols:
- `MC_CMD_GET_CAPABILITIES_V{5..12}_OUT_LEN`: response sizes grow from `V5`/`V6` through `V12`.
- `FLAGS1`, `FLAGS2`, `FLAGS3`: capability bitmaps for datapath, queue, filtering, timestamping, RSS, MAE, VDPA, CXL, encapsulated MCDI, NVRAM, and related features.
- Firmware identity fields: `RX_DPCPU_FW_ID`, `TX_DPCPU_FW_ID`, `RXPD_FW_VERSION`, `TXPD_FW_VERSION`, with enums for standard, low-latency, packed-stream, rules-engine, DPDK, BIST, and test firmware variants.
- Hardware/license fields: `HW_CAPABILITIES`, `LICENSE_CAPABILITIES`.
- PF/VF topology fields: `PFS_TO_PORTS_ASSIGNMENT`, `NUM_VFS_PER_PF`, with sentinel values `ACCESS_NOT_PERMITTED`, `PF_NOT_PRESENT`, `PF_NOT_ASSIGNED`, and `INCOMPATIBLE_ASSIGNMENT`.
- VI/PIO fields: `NUM_VIS_PER_PORT`, `VI_WINDOW_MODE`, `NUM_PIO_BUFFS`, `SIZE_PIO_BUFF`; `V12` adds `NUM_VIS_PER_PORT2` for ports 4-7.
- Queue/RSS capacity fields added in later versions: guaranteed RX buffer sizes, RSS indirection bounds, RSS context counts, queue-size bitmaps, indirect map count.
- `TEST_RESERVED` fields in `V8+` are explicitly opaque for production drivers.
- `MC_CMD_V2_EXTN` begins an extended-command encapsulation format with bitfields for extended command number, actual length, and message type.

Dependencies/integration role: this header is consumed by low-level MCDI request/response handling code. The macros encode firmware ABI offsets used with accessor helpers elsewhere in the driver. Feature negotiation likely depends on response length checks before reading fields marked “Not present on older firmware.”

Risks:
- ABI fragility: incorrect offsets, lengths, or bit positions would silently misparse firmware responses.
- Version drift: many versions duplicate fields with incremental additions; callers must use returned message length/version-aware parsing.
- Sentinel handling matters for PF/port/VF mappings; `INCOMPATIBLE_ASSIGNMENT` must be treated like unassigned by old drivers.
- `TEST_RESERVED` must remain opaque in production paths.
- Queue/RSS fields use constraints such as power-of-two table sizes and availability-vs-guarantee distinctions; treating “supported” as “always available” would be wrong.

Study notes:
- The chunk is mostly declarative protocol metadata, not executable logic.
- Later versions extend prior layouts by appending fields, preserving earlier offsets.
- `FLAGS2` contains datapath and firmware-service capabilities such as TSO variants, CTPIO, timestamping, sniffing, dynamic sensors, and queue init behavior.
- `FLAGS3` introduces newer platform/offload features: WOL, RSS table sizing, MAE, VDPA, encapsulated MCDI, external MAE, NVRAM abort, CXL config, and low-latency RX event suppression.
- When reading driver code using this header, look for response-length guards before access to `FLAGS2`, `FLAGS3`, RSS, queue-size, indirect-map, and port-extended fields.
