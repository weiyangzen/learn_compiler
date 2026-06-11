# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-kirkwood.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-kirkwood.c`
- Purpose: declarative Kirkwood/88F6xxx-family MVEBU pinctrl data covering several closely related SoCs and switch derivatives.
- Important symbols: variant macro `V(...)`, `enum kirkwood_variant`, large shared `mv88f6xxx_mpp_modes[]` table, per-SoC `mvebu_pinctrl_soc_info` instances (`mv88f6180_info`, `mv88f6190_info`, etc.), and OF match table carrying direct `soc_info` pointers.
- Dependencies/config: DT compatibles map directly to prebuilt `soc_info` objects; all variants use the generic MMIO probe helper `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: simplest MVEBU style besides Orion: per-compatible data object is already fully populated, probe only assigns `platform_data`.
- Risks: `nmodes` is set to `ARRAY_SIZE(mv88f6xxx_mpp_modes)` even for SoCs whose control range is shorter, so correctness relies on the core ignoring mode entries whose `pid` has no group; the shared mode table contains many variant-gated duplicates, which is easy to regress when adding pins or variants.
- Study notes: useful reference for the “single shared mode table + variant mask filtering + per-compatible soc_info” pattern.
