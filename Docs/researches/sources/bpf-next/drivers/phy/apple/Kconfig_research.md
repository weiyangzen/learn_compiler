# Research: sources/bpf-next/drivers/phy/apple/Kconfig

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/apple/Kconfig`
- Purpose: introduces `CONFIG_PHY_APPLE_ATC` for the Apple Type-C PHY driver.
- Important configuration: tristate, depends on Apple ARM64 or `COMPILE_TEST` without `GENERIC_ATOMIC64`, depends on `TYPEC`, selects `GENERIC_PHY` and `APPLE_TUNABLE`.
- Integration role: gates compilation of the Apple ATC PHY implementation and its tunable-firmware dependency.
- Risks: the non-Apple `COMPILE_TEST` path still excludes `GENERIC_ATOMIC64`, so some build environments will not cover it.
- Study notes: help text states the PHY spans USB2/USB3/USB4/Thunderbolt/DP, matching the very broad scope of `atc.c`.
