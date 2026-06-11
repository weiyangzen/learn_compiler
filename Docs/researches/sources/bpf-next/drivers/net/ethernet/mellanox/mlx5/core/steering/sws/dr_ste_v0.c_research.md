# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v0.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v0.c`
**Purpose.** Implements the ConnectX-5 / steering-format-v0 `mlx5dr_ste_ctx`: lookup-type encodings, tag/bitmask builders, action encoders, and modify-header field mappings for that hardware format.

**Important symbols/configuration.** Large enums define v0 lookup types, action types/opcodes, and modify-header hardware fields. `dr_ste_v0_action_modify_field_arr[]` maps software field IDs to hardware modify-header locations and L3/L4 typing constraints. Core builder families include Ethernet L2/L3/L4, MPLS, GRE, tunnel flex-parser fields, ICMP via flex parser, general-purpose metadata, steering registers, source GVMI/QP, and tunnel header fields. Action setters cover RX decap/pop-vlan/tag and TX push-vlan/encap/modify/counter programming. `ste_ctx_v0` wires all of these into the generic `mlx5dr_ste_ctx`.

**Dependencies.** Uses `dr_ste.h`, CRC/types helpers, generated mlx5 IFC field macros, and capability fields passed through `sb->caps` or domain state in `sb->dmn`.

**Integration role.** This is the concrete backend that `mlx5dr_ste_get_ctx_v0()` returns; generic matcher/rule code becomes real hardware encodings only through this file.

**Risks.** Builder functions commonly consume fields by zeroing them, sometimes across both spec and misc structs, so partial or duplicate encoding bugs can silently surface as “unsupported parameters” later. Several builders depend on flex-parser ID placement and parser bank selection, which is hardware-capability-sensitive. Source GVMI/QP handling reaches into peer-domain/vport capability state and can fail for disabled or invalid vports.

**Study notes.** Start from `ste_ctx_v0` at the bottom, then inspect one builder family end-to-end: bit-mask init, tag builder, and lookup-type selection. The action-setting functions are separate from match builders and are equally important for understanding full STE chain encoding.
