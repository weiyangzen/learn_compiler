# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.c

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.c`
- Purpose: flexible ACL key selection and encoding. It stores requested match elements in an internal scratch layout, picks a minimal set of hardware key blocks covering those elements, caches that selection, and emits encoded key/mask blocks.
- Important symbols: `mlxsw_afk_element_infos[]` defines the internal storage geometry for each logical key element; `struct mlxsw_afk_key_info` records the chosen block set and element-to-block mapping; `mlxsw_afk_picker()` is the greedy block-selection algorithm; `mlxsw_afk_encode()` emits hardware-formatted key and mask blocks.
- Selection logic: requested elements are tracked in `struct mlxsw_afk_element_usage`; the picker counts per-block “hits”, repeatedly chooses the block covering the most remaining elements, subtracts those hits, then emits high-entropy blocks first in `mlxsw_afk_keys_fill()`.
- Encoding model: values are first written into internal storage with `mlxsw_afk_values_add_u32()` / `_add_buf()`, then copied from storage into actual block layout using the block’s `struct mlxsw_afk_element_inst`; `u32_key_diff` supports hardware encodings that need a numeric adjustment.
- Dependencies visible here: `item.h` storage helpers, bitmap/list/refcount utilities, and caller-provided `struct mlxsw_afk_ops` block layouts plus encode/clear callbacks.
- Integration role: this is the common matcher-side companion to flexible actions; higher ACL code can request semantic fields instead of manually packing hardware blocks.
- Risks: the picker is greedy rather than exhaustive, so optimality is heuristic within the available block set; if `max_blocks` is too small, key-info creation fails; element/block consistency is only `WARN_ON()`-validated at create time.
- Study notes: read `mlxsw_afk_key_info_get()` and `mlxsw_afk_encode()` together; the first decides block topology, the second applies concrete values to that topology.
