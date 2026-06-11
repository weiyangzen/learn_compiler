# Research: sources/bpf-next/include/linux/soc/mediatek/infracfg.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/infracfg.h`
- Purpose: central register/bit definition header for MediaTek infracfg bus protection, clamp, and reset sequencing across many SoCs.
- Important symbols: large sets of `*_PROT_EN_*`, `*_STA*`, clamp, reset, and per-domain mask macros; exported helpers `mtk_infracfg_set_bus_protection()` and `_clear_bus_protection()`.
- Dependencies/integration: consumers pair SoC-specific register offsets and masks with a `regmap` to coordinate power-domain isolation and interconnect quiescing.
- Risks/study notes: this header is pure register metadata, so mixing masks between SoCs is an obvious failure mode. Some domains require multi-step sequences encoded only by naming (`STEP1`, `2ND`, etc.), not by API structure.
