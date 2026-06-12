# Chunk Research: chunk_30d742d1314c_0001

Source path: `sources/linux/include/linux/mlx5/mlx5_ifc.h`
Line range: 1-10840

## Scope

This chunk is the first, oversized slice of the Mellanox/NVIDIA mlx5 firmware interface contract header. It opens the `MLX5_IFC_H` include guard, includes `mlx5_ifc_fpga.h`, and then defines most of the generated command opcodes, object type values, capability selectors, command mailbox layouts, context layouts, event layouts, counter layouts, flow steering formats, and access-register formats used by mlx5 core, Ethernet, RDMA, devlink, eswitch, and DevX paths.

The range is declarative C only: enums, `#define`s, structs, unions, flexible-array layouts, and bitfield-sized `u8` arrays. It contains no functions and no executable statements. The visible top-level API surface has 681 top-level enum/define/struct/union declarations in this range. The chunk ends in the middle of `struct mlx5_ifc_mtutc_reg_bits`; lines after 10840 complete that register layout and continue the header.

## APIs And Data Defined

- Public include contract:
  - Include guard: `MLX5_IFC_H`.
  - Dependency include: `mlx5_ifc_fpga.h`, used by `union mlx5_ifc_hca_cap_union_bits` through `struct mlx5_ifc_fpga_cap_bits`.
- Firmware command/event/object numeric APIs:
  - Event type constants such as completion, CQ error, page fault, port state change, page request, command completion, FPGA error, and FPGA QP error.
  - `MLX5_SET_HCA_CAP_OP_MOD_*` selectors for general device, Ethernet offloads, ODP, atomic, RoCE, IPsec, general device 2, and port selection capability pages.
  - General object type values for SW ICM, GENEVE TLV options, virtio objects, match definers, modify-header objects, STC/RTC/STE, page tracking, and legacy object IDs such as MKEY, QP, RQ, SQ, TIR, TIS, CQ, flow counter, and FT alias.
  - `MLX5_CMD_OP_*` command opcodes spanning HCA lifecycle, page management, capabilities, SF/VHCA migration, memory keys, EQ/CQ/QP/SRQ/XRQ/DCT, vports, counters, rate limiting, scheduling, PD/UAR/XRCD/transport domain, congestion, L2 table, LAG, TIR/TIS/RQ/SQ/RMP/RQT, flow tables/groups/FTEs, packet reformat, modify-header contexts, FPGA QP operations, general objects, steering sync, crypto sync, PSP, other-VHCA access, WQE generation, VUID query, and `MLX5_CMD_OP_MAX`.
- Flow steering and match layout APIs:
  - Match-capability layouts: `flow_table_fields_supported`, `flow_table_fields_supported_2`, `flow_table_prop_layout`, and NIC/eswitch/port-selection/WQE-based steering capability structures.
  - Match-value layouts for outer/inner L2-L4 headers, IPv4/IPv6 address unions, MPLS, GRE/NVGRE, VXLAN/Geneve/GTPU/VXLAN-GPE, metadata registers, IPsec/MACsec/PSP syndrome fields, programmable sample fields, MACsec tags, and tunnel header words.
  - Flow destination and action APIs: destination formats, flow counter lists, `flow_context`, VLAN push formats, execute-ASO flow meter controls, packet reformat contexts, modify-header SET/ADD/COPY action layouts, action field IDs, match definer formats 0 through 32, match definer selector/mask layouts, and create/query wrappers for match definers and aliases.
- Capability and context layouts:
  - HCA capability pages: `cmd_hca_cap`, `cmd_hca_cap_2`, ODP, atomic, RoCE, per-protocol networking offloads, flow table NIC/eswitch, WQE-based flow table, eswitch, e-switch, port selection, QoS, debug, TLS, device memory, virtio emulation, TLP device emulation, MACsec, crypto, IPsec, and PSP.
  - Queue and transport contexts: `wq`, `qpc`, `sqc`, `rqc`, `rmpc`, `srqc`, `xrc_srqc`, `xrqc`, `dctc`, `cqc`, `eqc`, `tirc`, `tisc`, `rqtc`, scheduling context, address vector (`ads`), RoCE address, memory key context (`mkc`), HCA/NIC/eswitch vport contexts, and counter structures.
  - Counter and event unions: Ethernet/IB/physical/PCIe counter group layouts, resource dump layouts, health buffer, command completion event, CQ error, QP/DCT/completion events, page fault events, GPIO/port-state/stall/db-bf congestion events, and event union dispatch storage.
- Command mailbox layouts:
  - Query/create/modify/destroy input and output structs for common firmware objects: HCA, pages, MKEY, EQ, CQ, QP, SRQ, XRC SRQ, XRQ, RQ, SQ, RMP, DCT, TIS, TIR, RQT, scheduling elements, flow tables/groups/FTEs/counters, packet reformat contexts, modify-header contexts, PD, UAR, XRCD, transport domain, Q counters, L2 table entries, VXLAN UDP ports, vport contexts/counters/state, RoCE address, congestion status/statistics/parameters, VNIC environment, monitor counters, delegated VHCA, eswitch vports, and packet pacing rate limits.
  - Many command layouts use a consistent command header shape: `opcode`, optional `uid`, reserved bits, `op_mod`, object identifier fields, context payloads, and `status`/`syndrome` output fields.
- Access-register layouts:
  - Generic `access_register_in/out` with flexible `register_data`.
  - Visible register payloads include SLTP, SLRG, PVLC, PUDE, PTYS, MLCR, PTAS, PSPA, PQDR, PPSC, PPLR, PPLM, PPCNT, MPEIN, MPCNT, PPAD, PMTU, PMPR, PMPE, PMPC, PMLPN, PMLP, PMAOS, PLPC, PLIB, PLBF, PIPG, PIFR, PFCC, PELC, PEIR, MPEG-style congestion config, MPIR, and the beginning of MTUTC.

## Control Flow

There is no direct runtime control flow in this chunk. The control-flow contract is indirect and compile-time driven:

1. Consumer code allocates command buffers using `MLX5_ST_SZ_BYTES(name)`, `MLX5_ST_SZ_DW(name)`, `MLX5_UN_SZ_BYTES(name)`, or related macros from `include/linux/mlx5/device.h`.
2. Call sites populate fields with `MLX5_SET(name, buf, field, value)`, read fields with `MLX5_GET(name, buf, field)`, and take nested pointers with `MLX5_ADDR_OF(name, buf, field)`.
3. A command opcode from this chunk is stored in the visible `opcode` field and submitted through mlx5 command execution helpers outside this file.
4. Firmware interprets the byte layout exactly as described by these generated `*_bits` structs and returns status, syndrome, output identifiers, counters, or context data in the matching output layout.
5. Higher-level driver state machines use those returned identifiers and states to advance object lifecycles, for example QP transitions (`RST2INIT`, `INIT2RTR`, `RTR2RTS`, `RTS2RTS`, error/reset paths), HCA init/teardown, vport enable/disable, flow table creation, CQ/EQ setup, and page-management handshakes.

The chunk therefore influences real control flow by defining the field offsets, sizes, enum values, and opcode values that all command construction and response parsing depend on.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its declarations define the binary ABI between host driver code and mlx5 firmware. Consumers use the layouts to modify device state through firmware commands.
- Device state affected by consumers includes HCA lifecycle state, capability settings, ISSI, driver version, page ownership, memory keys and translations, PD/UAR/XRCD/transport domains, EQ/CQ/QP/SRQ/XRQ/RQ/SQ/RMP/TIR/TIS/RQT/DCT objects, flow tables/groups/FTEs, flow counters, packet reformat and modify-header contexts, scheduling hierarchy, vport state/context/counters, L2 table entries, RoCE addresses, congestion controls, packet pacing, monitor counters, delegated VHCA/eswitch vports, and port/register state.
- The bitfield model intentionally uses arrays such as `u8 field[0x20]`, not C bitfields. The true semantic size is in bits; byte offsets and masks are computed by macros in `device.h`.
- Flexible tails such as `pas[]`, `register_data[]`, `flow_statistics[]`, `destination[]`, `actions[]`, `record[]`, `payload[]`, `gid[]`, `pkey[]`, `current_uc_mac_address[]`, and `vuid[]` are variable-length firmware payloads. Callers must size command buffers separately from the fixed struct size.
- Unions encode firmware variants selected by op_mods, capability selectors, register IDs, flow table type, packet reformat type, or context flags. The header does not enforce the selector-to-union-member relationship at compile time.

## Dependencies

- `sources/linux/include/linux/mlx5/device.h` defines the token-pasting access macros that turn names like `create_qp_in`, `qpc`, and `mkc` into `struct mlx5_ifc_*_bits` offsets and sizes.
- `sources/linux/include/linux/mlx5/mlx5_ifc_fpga.h` is included by this chunk and supplies FPGA capability/layout types used inside the HCA capability union.
- Later mlx5-specific IFC headers depend on shared general-object command headers from this chunk; for example `sources/linux/include/linux/mlx5/mlx5_ifc_vdpa.h` uses `mlx5_ifc_general_obj_in_cmd_hdr_bits` and `mlx5_ifc_general_obj_out_cmd_hdr_bits`.
- mlx5 core consumers include command builders in `drivers/net/ethernet/mellanox/mlx5/core/`, especially transport object, flow steering, vport, eswitch, counters, page management, rate limiting, PD/MR, ECPF, and access-register code.
- RDMA consumers in `drivers/infiniband/hw/mlx5/` use these layouts for QP, CQ, SRQ/XRC/XRQ, MR/MKEY/UMR, MAD, counters, ODP page-fault resume, congestion, packet pacing, and DevX command validation.
- Firmware command transport, endian conversion, allocation, and execution are external to this chunk. This file defines what bytes must be sent or received, not when commands are legal or how completions are synchronized.

## Risks And Invariants

- ABI fidelity is the primary invariant. Any field-size, field-order, enum-value, opcode, or reserved-padding change can corrupt firmware command buffers while still compiling.
- The `u8 field[bit_count]` convention is non-obvious. Treating these as byte arrays during manual edits or external parsing would produce wrong offsets by a factor of eight.
- Access macros rely on exact token names. Renaming a struct suffix, field, enum, or union member can break many `MLX5_SET/GET/ADDR_OF` call sites even if the numeric layout is unchanged.
- Reserved fields are part of the layout. Removing or resizing `reserved_at_*` arrays shifts later fields and breaks the ABI.
- Flexible-array payloads require caller-side length calculations. Using only `MLX5_ST_SZ_BYTES(...)` for commands with trailing PAS lists, actions, counters, register data, destinations, or context arrays can under-allocate.
- Many objects have create/query/modify/destroy pairs with similar but not identical layouts. Copying fields across command families can silently set the wrong object ID, uid, op_mod, or context location.
- QP, CQ, EQ, DCT, RQ/SQ/RMP/SRQ/XRQ, and vport state enums are firmware state contracts. Higher layers may validate transitions, but this header does not encode transition legality.
- Several out layouts use the common `status`/`syndrome` prefix, but some also return object IDs or ICM addresses in nearby fields. Consumers must use the exact matching output layout for the command opcode.
- Object type capability bitmasks mix direct object IDs and low numbered bit positions, including high object IDs near `0xffxx`. Bit shifts must stay in the intended integer width.
- Some definitions use kernel helpers such as `BIT()` and `DECLARE_FLEX_ARRAY()`, so this header assumes normal Linux kernel include context rather than standalone C compilation.
- The chunk includes generated-looking spelling and naming quirks, such as repeated `emualtion` field names and mixed uppercase hex literals. These names are part of the API surface and should not be normalized casually.

## Unresolved Cross-Chunk References

- The range ends at line 10840 inside `struct mlx5_ifc_mtutc_reg_bits`, after `freq_adj_units` and before `log_max_freq_adjustment`, `operation`, `freq_adjustment`, UTC seconds/nanoseconds, and time adjustment fields. The complete MTUTC register layout is outside this chunk.
- The closing brace for `mlx5_ifc_mtutc_reg_bits`, subsequent register/object definitions, any trailing command layouts, and the final `#endif` are after line 10840.
- The `mlx5_ifc_fpga.h` contents are outside this chunk, so the exact FPGA capability fields embedded in `mlx5_ifc_hca_cap_union_bits` are not described here.
- Command legality, object lifecycle validation, locking, memory allocation, firmware submission, completion handling, and error recovery live in mlx5 core/RDMA source files outside this chunk.
- The authoritative generator or firmware specification behind these layouts is not visible here; field meanings are inferred from names and consumers, while exact hardware semantics remain external.
