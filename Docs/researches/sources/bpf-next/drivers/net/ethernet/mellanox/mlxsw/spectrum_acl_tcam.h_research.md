# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.h

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.h`
- Purpose: internal contract header for the ACL TCAM subsystem, defining shared structs, backend ops, profile ops, constants, and helper prototypes for C-TCAM, A-TCAM, ERP, and Bloom-filter layers.
- Important symbols: `struct mlxsw_sp_acl_tcam`, `struct mlxsw_sp_acl_profile_ops`, `struct mlxsw_sp_acl_tcam_region`, `struct mlxsw_sp_acl_ctcam_*`, `struct mlxsw_sp_acl_atcam_*`, and ERP/BF interfaces. `MLXSW_SP_ACL_TCAM_MASK_LEN` derives mask size from `PTCEX` flex-key blocks.
- Dependencies/integration: every ACL TCAM implementation file in this subset includes it. The flexible-array `priv[]` members make backend-specific storage sizes part of the contract.
- Risks: this header is effectively the subsystem ABI; mismatched `*_priv_size` values or incorrect container assumptions would corrupt memory. The type graph is dense, so ownership rules are mostly implicit in naming and companion `.c` files.
- Study notes: use this file as a legend while reading the implementation files. It shows which pieces are generic orchestration versus backend-specific callbacks.
