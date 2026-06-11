# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.h

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.h`
- Purpose: public definitions for flexible ACL key elements, block descriptors, element-usage bitmaps, key-info handles, and encoding helpers.
- Important symbols: `enum mlxsw_afk_element` enumerates logical match fields; `struct mlxsw_afk_element_inst` describes where one logical element lives inside a hardware block; `struct mlxsw_afk_block` groups instances under a hardware encoding ID; `struct mlxsw_afk_ops` lets a backend define its block repertoire and encoding hooks.
- Configuration details: `MLXSW_AFK_ELEMENT_STORAGE_SIZE` fixes the internal scratchpad size; helper macros generate element metadata and block descriptors; `mlxsw_afk_element_usage_*()` provides the small bitmap API used by the picker.
- Integration role: this is the schema/contract used by backend-specific ACL code to describe hardware key layouts and by common code to request/encode keys.
- Risks: the comment explicitly warns that adding elements may require increasing `MLXSW_AFK_ELEMENT_STORAGE_SIZE`; subset checks are manual bitmap scans rather than richer validation; `avoid_size_check` exists, so some block definitions intentionally bypass normal geometry checks.
- Study notes: understand the difference between element “info” (internal storage layout) and element “inst” (placement in a concrete hardware block).
