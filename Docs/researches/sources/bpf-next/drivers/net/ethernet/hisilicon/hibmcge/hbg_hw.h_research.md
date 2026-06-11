# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.h`
- Purpose: register accessor helpers/macros and hardware function declarations.
- Important symbols/config: inline `hbg_reg_read/write/read64/write64`, field helpers `hbg_reg_read_field`, `hbg_field_modify`, `hbg_reg_write_field`, plus all exported low-level control functions.
- Dependencies/integration: central inclusion point for MMIO access across the driver; depends on `bitfield.h` and non-atomic 64-bit IO helpers.
- Risks/study notes: `hbg_reg_write_field` performs read-modify-write, so callers implicitly depend on single-writer assumptions for those registers.
