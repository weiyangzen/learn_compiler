# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.h`
- Purpose: defines MAC/MMIO offsets and register field helpers for the v2 driver.
- Important symbols/config: MAC register offsets, field positions/lengths, and helper macros `SET_REG_BITS`, `SET_REG_BIT`, `GET_REG_BITS`.
- Dependencies/integration: shared by MAC and MDIO code; `xgene_set_reg_bits`/`xgene_get_reg_bits` are the core pack/unpack helpers.
- Risks/study notes: the helpers use `GENMASK(pos + len, pos)` instead of `GENMASK(pos + len - 1, pos)`, which appears off-by-one and can widen every multi-bit field by one bit; that makes this header a key audit point.
