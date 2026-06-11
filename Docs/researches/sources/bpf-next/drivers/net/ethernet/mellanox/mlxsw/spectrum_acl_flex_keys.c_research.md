# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_keys.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_keys.c`
- Purpose: defines hardware flex-key block layouts and AFK encoding ops for Spectrum-1, Spectrum-2, and Spectrum-4.
- Important symbols: per-generation `mlxsw_afk_block` tables map semantic elements such as MAC/IP/VRF/L4 fields onto block encodings; `mlxsw_sp1_afk_ops`, `mlxsw_sp2_afk_ops`, and `mlxsw_sp4_afk_ops` publish encode/clear implementations; Spectrum-2/4 use packed 36-bit block placement via `mlxsw_sp2_afk_blocks_layout`.
- Dependencies/integration: consumed by `mlxsw_afk_create()` and every rule/key encoder in the ACL stack; element names must match `core_acl_flex_keys.h` semantics and hardware register layouts.
- Risks: these offsets, widths, and block IDs are hardware-contract code; subtle mistakes would silently corrupt matching behavior. Generation differences matter: VRID width, source-port encoding, and high-entropy block selection vary between Spectrum-2 and Spectrum-4.
- Study notes: separate “which fields exist in a block” from “how blocks are packed into the final encoded key”. Spectrum-4 reuses Spectrum-2 block packing but swaps in a different block catalog.
