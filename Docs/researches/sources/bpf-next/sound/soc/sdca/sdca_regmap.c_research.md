# Research: sources/bpf-next/sound/soc/sdca/sdca_regmap.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_regmap.c`
- Purpose: Regmap policy/helpers for SDCA function registers: readability/writability/volatility/deferrable checks, MBQ sizing, default-constant population, and cache priming.
- Key symbols: `sdca_regmap_readable()`/`writeable()` gate access based on entity/control lookup, CN membership, mode, and access layers; `sdca_regmap_populate_constants()` emits DisCo constants and reset defaults as `reg_default`s; `sdca_regmap_write_defaults()` writes default/fixed controls and pre-reads nonvolatile state.
- Dependencies/integration: used by the class-function driver when constructing SoundWire regmaps and restoring/cacheing function state.
- Risks/study notes: address resolution hinges on `SDW_SDCA_CTL_*` decoding into parsed entities/controls; reset values are treated like constants for cache seeding; nonvolatile controls without explicit defaults are read once to make them cache-available while runtime suspended.
