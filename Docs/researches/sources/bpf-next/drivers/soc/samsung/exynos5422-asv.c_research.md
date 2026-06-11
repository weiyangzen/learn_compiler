# Research: sources/bpf-next/drivers/soc/samsung/exynos5422-asv.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos5422-asv.c`
- Purpose/integration: Implements Exynos5422 Adaptive Supply Voltage setup; huge `asv_arm_table`/`asv_kfc_table` datasets provide frequency-to-voltage bins, `exynos5422_asv_init()` selects the proper table/group from CHIPID/AUX info, then installs an `opp_get_voltage` callback for OPP rewriting.
- Key details/risks: Group selection comes from either signed SG fields or IDS/HPM thresholds in `__asv_limits`; offset-voltage logic sets per-subsystem base/high/low offsets from AUX bits and applies them in `exynos5422_asv_opp_get_voltage()`. Risks include extreme dependence on packaging bitfields and table indexing, plus a visible unit inconsistency in KFC frequency columns (`1500000` vs `1500` style entries across tables) that is worth verifying against the consumer’s expected units.
