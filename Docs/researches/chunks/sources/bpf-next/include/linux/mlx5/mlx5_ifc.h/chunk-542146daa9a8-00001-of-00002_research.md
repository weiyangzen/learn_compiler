## `sources/bpf-next/include/linux/mlx5/mlx5_ifc.h`

**Purpose:**  
This header is a hardware/firmware interface contract for Mellanox/NVIDIA `mlx5` devices. It defines command opcodes, event codes, object type IDs, capability layouts, command input/output mailboxes, context records, register layouts, and flow steering match/action encodings. The visible chunk is declarative ABI data only: no executable logic.

**Important symbols/configuration:**
- `MLX5_CMD_OP_*` enumerates firmware command opcodes for HCA lifecycle, pages, QP/CQ/EQ/SRQ/RQ/SQ/TIR/TIS/RQT, flow tables, counters, vports, QoS, crypto, migration, general objects, and FPGA commands.
- `MLX5_OBJ_TYPE_*` and `MLX5_GENERAL_OBJ_TYPES_CAP_*` define firmware object namespaces and capability bits.
- Capability structs include `mlx5_ifc_cmd_hca_cap_bits`, `mlx5_ifc_cmd_hca_cap_2_bits`, `mlx5_ifc_flow_table_*_cap_bits`, `mlx5_ifc_qos_cap_bits`, `mlx5_ifc_ipsec_cap_bits`, `mlx5_ifc_macsec_cap_bits`, `mlx5_ifc_psp_cap_bits`, `mlx5_ifc_crypto_cap_bits`, `mlx5_ifc_roce_cap_bits`, and `mlx5_ifc_odp_cap_bits`.
- Flow steering is heavily represented: match parameter structs, flow table/group/FTE commands, packet reformat contexts, modify-header actions, match definers, destination formats, execute-ASO flow meter control.
- Queue/resource contexts include `mlx5_ifc_qpc_bits`, `cqc`, `eqc`, `rqc`, `sqc`, `tirc`, `tisc`, `srqc`, `xrc_srqc`, `xrqc`, `rmpc`, and `rqtc`.
- Many command structs follow a consistent mailbox pattern: `opcode`, optional `uid`, `op_mod`, object identifier, context body, and output `status`/`syndrome`.
- Register layouts visible include port/link/counter/control registers such as `ptys`, `ppcnt`, `pmtu`, `pfcc`, `pplm`, `pmaos`, `mpein`, `mpcnt`, and others.

**Dependencies:**  
The file includes `mlx5_ifc_fpga.h`. It also relies on Linux kernel types/macros visible by inclusion context, notably `u8`, `BIT()`, and `DECLARE_FLEX_ARRAY`. The structs intentionally encode bit widths as `u8 field[0xN]`, matching the mlx5 IFC generator/style rather than normal C bitfields.

**Integration role:**  
This header is the central schema used by mlx5 core, Ethernet, RDMA, eswitch, flow steering, firmware command, and register-access code to pack/unpack firmware command mailboxes. The definitions are ABI-sensitive: callers likely use generated access macros elsewhere to address fields by name and bit offset.

**Risks/constraints:**
- Layout values are firmware ABI. Changing field order, sizes, enum values, or reserved padding would break command encoding.
- Reserved fields must generally remain zeroed by callers; this header documents required padding.
- Flexible array members such as `pas[]`, `destination[]`, `flow_statistics[]`, and register payloads require exact allocation sizing by command-specific code.
- Several names appear misspelled, e.g. `emualtion` and `trasport`; these are part of the existing source API and should not be “fixed” casually.
- Capability bits gate command usage. Code using these layouts must check caps before issuing commands for features like IPsec, MACsec, PSP, SHAMPO, migration, dynamic MSIX, match definers, and WQE-based steering.
- This is chunk 1 of 2 and ends mid-definition at `mlx5_ifc_mtutc_reg_bits`, so time/UTC register coverage is incomplete here.

**Study notes:**  
Read this file as a schema, not as implementation. The most useful path is to group symbols by firmware domain: HCA capabilities, object lifecycle commands, queue contexts, flow steering, vport/eswitch, counters/registers, and crypto/offload extensions. For compiler or binary-tooling study, the key lesson is how a C header can model a packed hardware protocol without C bitfields, using array lengths as bit-width metadata consumed by accessor macros or code generation.
