# Research: sources/bpf-next/drivers/block/drbd/drbd_state.h

Source group: `group-001064-c1d30cd41786`
Grouped report: `Docs/researches/groups/group-001064-c1d30cd41786_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_state.h`
- Purpose: public state-transition interface and macro layer for building readable state masks/values.
- Important symbols:
  - Mutation macros: `NS`, `NS2`, `NS3` create `(mask, value)` pairs; `_NS`, `_NS2`, `_NS3` construct full next-state values from the current device state.
  - Bit masks such as `role_MASK`, `conn_MASK`, `susp_MASK`.
  - `enum chg_state_flags` defines semantics like `CS_HARD`, `CS_VERBOSE`, `CS_WAIT_COMPLETE`, `CS_SERIALIZE`, `CS_LOCAL_ONLY`, display-control bits `CS_DC_*`, and `CS_INHIBIT_MD_IO`.
  - `union drbd_dev_state` packs role/peer/conn/disk/pdsk and pause bits into an endian-sensitive bitfield.
- Dependencies/configuration: relies on `union drbd_state`, DRBD enums, and `drbd_read_state()` from other headers. Bitfield layout is ABI-sensitive to `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: consumed throughout DRBD to express state updates concisely and consistently; also exports the transition APIs and aggregation helpers used by worker, receiver, and admin code.
- Risks:
  - Macro API is compact but easy to misuse; callers must know whether a callee expects `(mask, val)` or a fully materialized next-state.
  - `CS_ORDERED` and `CS_DC_MASK` use additive composition rather than bitwise `|`; numerically safe here because members are disjoint powers of two, but stylistically easy to misread.
  - Packed bitfields make layout assumptions explicit; any enum growth beyond allocated widths would be dangerous.
- Study notes: treat `NS(...)` as the normal external request form and `_NS(...)` as the locked/internal form. The header comment accurately describes the intended calling convention.
