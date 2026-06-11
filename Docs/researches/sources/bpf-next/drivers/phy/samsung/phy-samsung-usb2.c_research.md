# Research: sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.c`
- Purpose: generic Samsung USB1.1/2.0 PHY provider that binds a SoC-specific config table from DT and exposes one or more `struct phy` instances.
- Important symbols: `samsung_usb2_phy_power_on/off()` sequence regulator -> controller clock -> ref clock -> SoC callback; `samsung_usb2_phy_xlate()` indexes `args->args[0]`; `samsung_usb2_phy_probe()` allocates a flex-array `instances[]`, maps PHY/PMU/sysreg resources, gets `"phy"`/`"ref"` clocks, optional `"vbus"` regulator, and creates all PHYs.
- Dependencies/config: relies on `of_device_get_match_data()`, `syscon_regmap_lookup_by_phandle()` for `"samsung,pmureg-phandle"` and optional `"samsung,sysreg-phandle"`, plus config objects gated by `CONFIG_PHY_EXYNOS*`/`CONFIG_PHY_S5PV210_USB2`.
- Integration role: thin framework layer; SoC behavior lives in per-SoC config callbacks and tables declared in the header.
- Risks/study notes: shared clocks/regulator are enabled per-instance with no explicit refcounting here, so correctness depends on PHY consumer lifecycle and SoC callbacks. Locking only wraps SoC power callbacks, implying register programming races were expected there, not around clock/regulator operations.
