# Research: sources/bpf-next/drivers/net/phy/realtek/Kconfig

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/realtek/Kconfig`
- Purpose: Kconfig for Realtek PHY support and optional hwmon exposure.
- Important symbols: `REALTEK_PHY` enables the driver and selects `PHY_PACKAGE`; `REALTEK_PHY_HWMON` adds temperature sensor support.
- Configuration details: `REALTEK_PHY_HWMON` depends on `HWMON` and avoids illegal built-in/module combinations with `!(REALTEK_PHY=y && HWMON=m)`.
- Integration role: separates optional monitoring support into a feature flag while keeping the main driver symbol simple.
- Risks: none in logic; the dependency expression is the main subtlety.
- Study notes: shows that Realtek hwmon support is optional and packaged as a secondary object.
