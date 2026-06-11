# Research: sources/bpf-next/drivers/net/ethernet/3com/typhoon.h

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/3com/typhoon.h`
Purpose: hardware/firmware ABI header for Typhoon descriptors, shared-memory layout, commands, register offsets, boot protocol, offload bits, and firmware image format.

Important symbols/configuration:
- Ring state ABI: `struct basic_ring`, `struct transmit_ring`, `struct typhoon_indexes`, `struct typhoon_interface`.
- Data-path descriptors: `struct tx_desc`, `struct tcpopt_desc`, `struct ipsec_desc`, `struct rx_desc`, `struct rx_free`.
- Control ABI: `struct cmd_desc`, `struct resp_desc`, `struct stats_resp`, `struct sa_descriptor`.
- Command helpers: `INIT_COMMAND_NO_RESPONSE`, `INIT_COMMAND_WITH_RESPONSE`.
- Firmware tooling ABI: `struct typhoon_file_header`, `struct typhoon_section_header`.
- MMIO/register protocol: `TYPHOON_REG_*`, `TYPHOON_BOOTCMD_*`, `TYPHOON_STATUS_*`, interrupt bits, filter/offload/WoL bits.

Dependencies:
- Linux endian types/macros (`__le*`, `__be32`, `cpu_to_le*`).
- Consumed directly by `typhoon.c`.

Integration role:
- Defines the binary contract shared by host driver, onboard firmware, and firmware image parser/loader.
- Packed structs and constant values here are effectively ABI-stable for device operation.

Risks:
- Heavy use of `__packed`; any accidental layout change would break DMA/shared-memory semantics.
- Several fields are “opaque” cookies returned by firmware; misuse would corrupt Tx/Rx reclamation.
- Register/command meanings are partially doc-driven and partially reverse-engineered/commented as such.

Study notes:
- Read this before `typhoon.c`; nearly every function in the C file manipulates these packed formats.
- The same `cmd_desc` layout underpins both transmit descriptors and command/response rings, which explains shared ring-index math.
