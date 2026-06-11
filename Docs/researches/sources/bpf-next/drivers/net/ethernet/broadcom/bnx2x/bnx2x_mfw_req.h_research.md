# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_mfw_req.h

Source group: `group-002408-20a896215a06`
Grouped report: `Docs/researches/groups/group-002408-20a896215a06_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_mfw_req.h`

Defines the driver-to-management-firmware data contract for the `bnx2x` Ethernet/FCoE/iSCSI path. This is a pure ABI/header file: it fixes field layouts, bit encodings, and union variants that a driver and management side must interpret identically.

Purpose:
- Describes capability reporting for FCoE via `struct fcoe_capabilities`.
- Describes OEM/NCSI-shared payload via `struct glob_ncsi_oem_data`.
- Defines per-function statistics payloads for Ethernet, FCoE, and iSCSI.
- Provides `union drv_info_to_mcp` as the multiplexed payload container, keyed externally by `enum drv_info_opcode`.

Important symbols/configuration:
- Port/path sizing constants: `PORT_0`, `PORT_1`, `PORT_MAX`, `NVM_PATH_MAX`.
- FCoE capability bitfields are packed into four `u32`s using mask/shift macros such as `FCOE_IOS_PER_CONNECTION_MASK` and `FCOE_LOGINS_PER_PORT_SHIFT`.
- `capability4` uses flag bits rather than packed numeric fields: `FCOE_CAPABILITY4_STATEFUL`, `STATELESS`, and `CAPABILITIES_REPORTED_VALID`.
- `DRV_INFO_CUR_VER` is the visible protocol version marker for this header’s driver-info format.
- `enum drv_info_opcode` selects one of three stats payload types: Ethernet, FCoE, iSCSI.
- `struct eth_stats_info` includes feature encoding in `feature_flags`, with masks for checksum offload, LSO, TOE, and a packed boot mode (`PXE`, `ISCSI`, `FCOE`).
- `struct fcoe_stats_info` and `struct iscsi_stats_info` use split low/high `u32` counters for 64-bit-like byte/frame/PDU accounting.

Dependencies:
- Uses kernel fixed-width integer types (`u8`, `u32`), so it depends on prior inclusion of appropriate kernel type headers elsewhere.
- No functions or inline helpers are present; consumers must apply the mask/shift macros manually.
- The union/opcode design implies coordination with code that chooses the correct union member based on `drv_info_opcode`.

Integration role:
- Acts as an inter-component serialization schema between the network driver and management firmware/MCP/NCSI-facing logic.
- `glob_ncsi_oem_data` embeds `fcoe_features[NVM_PATH_MAX][PORT_MAX]`, so port/path indexing must match the rest of the driver/firmware stack.
- `union drv_info_to_mcp` centralizes transport of one stats record at a time; correct opcode-to-member matching is essential for safe interpretation.

Risks:
- ABI fragility: field order, padding, and array sizes must not change casually.
- No explicit packing annotations are present; layout stability depends on both sides using compatible C ABI expectations.
- Comments state semantic sizes that differ from storage size, e.g. MAC addresses are “actual size 6 bytes” but stored in `u8[8]`; writers/readers must agree on padding/endian treatment.
- Several counters are split into `_lo`/`_hi`; readers must reconstruct them consistently and handle rollover correctly.
- `version[12]` / `ETH_STAT_INFO_VERSION_LEN` are fixed-size, padded buffers with no guarantee of NUL termination.

Study notes:
- Treat this file as a protocol definition first, not ordinary internal structs.
- The main things to trace in implementation code are: where `drv_info_opcode` is chosen, how `feature_flags` and FCoE capability words are encoded/decoded, and how union payloads are copied to firmware-facing buffers.
- Pay attention to every comment that defines semantic encoding, because several fields rely on convention rather than stronger type structure.
