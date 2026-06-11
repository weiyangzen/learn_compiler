# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sbq_cmd.h

Source group: `group-002504-c0ac7e45c245`
Grouped report: `Docs/researches/groups/group-002504-c0ac7e45c245_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sbq_cmd.h`
Purpose: shared firmware/software definition of sideband queue command formats used for PHY/CGU register access.

Important symbols/configuration:
- Opcodes: `enum ice_sbq_opc` with neighbor-device request/event values.
- Wire-format structs: `ice_sbq_cmd_desc`, `ice_sbq_evt_desc`, `ice_sbq_msg_req`, `ice_sbq_msg_cmpl`.
- Device IDs: `ice_sbq_dev_phy_0`, `ice_sbq_dev_cgu`, `ice_sbq_dev_phy_0_peer`, `ice_sbq_dev_cgu_peer`.
- Message operation selection: `ice_sbq_msg_rd`, `ice_sbq_msg_wr`.
- Internal convenience wrapper: `struct ice_sbq_msg_input`.

Dependencies:
- Fixed-width kernel integer and little-endian types.
- Used by PTP and likely other ICE hardware-management paths through `ice_sbq_rw_reg`.

Integration role:
- This is the transport contract for sideband register transactions. `ice_ptp_hw.c` builds `ice_sbq_msg_input` instances, which are then serialized into this firmware-visible format by lower layers.

Risks:
- Layout and endianness are protocol-critical; any field change is effectively a firmware ABI break.
- The header mixes firmware-visible descriptors with a software-only helper struct, so callers must know which is safe to expose on the wire.

Study notes:
- Read this together with the PTP sideband helpers: the PTP code mostly varies `dest_dev`, `opcode`, and split address fields.
- `ice_sbq_msg_input` is the practical entry point for driver code; the descriptor structs explain the underlying transport.
