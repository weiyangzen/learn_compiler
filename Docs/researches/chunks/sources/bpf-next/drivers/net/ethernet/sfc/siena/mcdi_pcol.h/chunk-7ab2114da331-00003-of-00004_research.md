## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

This chunk is a generated-looking MCDI protocol header for the Solarflare/Xilinx `sfc/siena` Ethernet driver. It defines wire-format constants for management-controller commands: command IDs, request/response lengths, field byte offsets, field lengths, bit positions, bit widths, enum values, and privilege categories.

Important visible areas:

- `MC_CMD_GET_CAPABILITIES_V2_OUT` through `MC_CMD_GET_CAPABILITIES_V9_OUT` describe progressively larger capability response layouts.
- Capability fields include:
  - `FLAGS1`, `FLAGS2`, and later `FLAGS3` bitfields.
  - RX/TX DPCPU firmware IDs.
  - RXPD/TXPD firmware version fields split into `REV` and `TYPE`.
  - hardware and license capability words.
  - PF-to-port assignment arrays and VF counts.
  - VI, descriptor-cache, PIO, CTPIO, VFIFO stuffing, MAC stats, filter mark, RX buffer size, RSS, WOL, MAE, VDPA, and test-reserved capability data.
- `MC_CMD_V2_EXTN` defines an encapsulation format for v2 extended commands, including extended command number, actual command length, and message type.
- Command blocks define ABI layouts for operations such as:
  - `MC_CMD_LINK_PIOBUF` / `UNLINK_PIOBUF`
  - `MC_CMD_VSWITCH_ALLOC`, `FREE`, `QUERY`
  - `MC_CMD_VPORT_ALLOC`, `FREE`
  - `MC_CMD_VADAPTOR_ALLOC`, `FREE`, `SET_MAC`, `GET_MAC`, `QUERY`
  - `MC_CMD_EVB_PORT_ASSIGN`
  - `MC_CMD_RDWR_A64_REGIONS`
  - `MC_CMD_ONLOAD_STACK_ALLOC`, `FREE`
  - `MC_CMD_RSS_CONTEXT_ALLOC`, `FREE`, `SET_KEY`, `GET_KEY`, `SET_TABLE`, `GET_TABLE`, `WRITE_TABLE`, `READ_TABLE`, `SET_FLAGS`, partial `GET_FLAGS`

Dependencies are macro-level rather than C type dependencies. Visible external symbols include privilege categories such as `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_GENERAL`, and `SRIOV_CTG_ADMIN`, which must be defined elsewhere. Consumers also need accessor helpers capable of interpreting byte offsets, bit positions, little-endian fields, arrays, and variable-length MCDI payloads.

Integration role: this file is an ABI contract between the kernel driver and NIC management firmware. Driver code should use these constants to pack commands and unpack responses exactly. The repeated versioned capability layouts allow the driver to check response length before reading fields added by newer firmware.

Main risks:

- Many fields are only present on newer firmware; comments repeatedly require length checks before access.
- Several enum values intentionally alias each other, such as `FULL_FEATURED`/`VSWITCH` and `FIRST_PKT`/`TESTFW_TELEMETRY`; code must not assume enum names are unique values.
- Bit aliases exist, for example `INIT_EVQ_TYPE_SUPPORTED` and `INIT_EVQ_V2`, and `EQUAL_STRIDE_SUPER_BUFFER` / `EQUAL_STRIDE_PACKED_STREAM`.
- ABI offsets are fixed; changing these macros or using wrong response-version constants would corrupt command parsing.
- RSS handling has compatibility traps: selectable table-size support changes which commands should be used, and newer RSS mode fields must only be set when `ADDITIONAL_RSS_MODES` is reported.
- Some fields are explicitly opaque or test-only, such as `TEST_RESERVED`; production driver logic should not interpret them.

Study notes: read this as protocol data, not business logic. The pattern is command ID, privilege category, input layout, output layout, then nested field constants. For capability responses, compare versions by appended fields: V3 adds VI window and VFIFO stuffing data; V4 adds MAC stats count; V5 adds filter mark maximum; V6 adds guaranteed RX buffer sizes; V7 adds `FLAGS3`; V8 adds opaque test-reserved data; V9 adds detailed RSS sizing and pool limits.
