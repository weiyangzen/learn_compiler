# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/item.h

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/item.h`
- Purpose: generic field-accessor framework for packed mlxsw command/register layouts, generating typed get/set helpers from offset/bit metadata.
- Important symbols: `struct mlxsw_item` captures byte offset, per-index stepping, shift, width, and special handling; `__mlxsw_item_get{8,16,32,64}()` and matching setters do endian-aware extraction/insertion; macro families `MLXSW_ITEM*`, `MLXSW_ITEM*_INDEXED`, `MLXSW_ITEM_BUF*`, `MLXSW_ITEM_BIT_ARRAY` emit static descriptors plus inline helpers.
- Dependencies: Linux endian/bit helpers and string functions. This header is consumed broadly by protocol-layout headers such as `pci_hw.h`.
- Integration role: foundational binary-tooling layer. It turns register schemas into readable helper names and centralizes bounds/alignment checks for ABI field access.
- Risks: misuse is caught with `BUG()` in offset/type-size mismatch cases, so bad metadata is a kernel-crashing bug, not a recoverable error. Bit-array indexing logic is big-endian oriented and nontrivial.
- Study notes: `no_real_shift` is an escape hatch for fields whose encoded bits are already pre-shifted. `MLXSW_ITEM32_LP` is a specialized helper for split local-port fields.
