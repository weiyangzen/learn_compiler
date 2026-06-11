# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/soc.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/soc.c`
- Purpose: supports the MT7622 on-SoC WMAC variant using platform-device probing and syscon-backed infracfg access.
- Important symbols: `mt7622_wmac_init()` only activates on `is_mt7622()` and resolves the `mediatek,infracfg` phandle into `dev->infracfg`; `mt7622_wmac_probe()` maps MMIO resources and delegates to `mt7615_mmio_probe()`.
- Integration role: exposes `mt7622_wmac_driver`, which is conditionally registered from `mmio.c` module init when `CONFIG_MT7622_WMAC` is enabled.
- Dependencies: relies on device tree, syscon/regmap, and the same MMIO core as PCI.
- Risks: initialization is shallow but platform data correctness is external; missing `mediatek,infracfg` phandle is fatal for MT7622 only.
- Study notes: this file mainly proves the driver family spans PCI and SoC-instantiated MMIO with minimal divergence.
