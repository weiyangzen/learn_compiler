# Research: sources/bpf-next/drivers/net/phy/realtek/Makefile

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/realtek/Makefile`
- Purpose: build rules for the Realtek PHY module.
- Important symbols: composite object `realtek.o` is built from `realtek_main.o` and conditionally `realtek_hwmon.o`.
- Integration role: keeps hwmon support link-time optional behind `CONFIG_REALTEK_PHY_HWMON`.
- Risks: maintenance alignment with Kconfig/source naming.
- Study notes: useful for understanding that `realtek_hwmon.c` is not standalone.
