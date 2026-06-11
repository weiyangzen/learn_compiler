# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/Kconfig

Source group: `group-002369-0498a7fdb3b4`
Grouped report: `Docs/researches/groups/group-002369-0498a7fdb3b4_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/Kconfig`
- Purpose: build-time configuration for the newer Marvell 88E6xxx DSA fabric driver family, explicitly excluding 88E6060.
- Important symbols/configuration: `NET_DSA_MV88E6XXX` tristate selects `IRQ_DOMAIN`, `NET_DSA_TAG_EDSA`, and `NET_DSA_TAG_DSA`; optional `NET_DSA_MV88E6XXX_PTP` depends on both the switch driver and `PTP_1588_CLOCK`; `NET_DSA_MV88E6XXX_LEDS` defaults to `y` and depends on LED class plus triggers.
- Dependencies: Kconfig ties the driver to DSA core and optional PTP/LED subsystems.
- Integration role: controls whether the composite `mv88e6xxx` object set in the Makefile is built, and whether PTP/LED objects are included.
- Risks: default-enabled LED support increases feature surface unless explicitly disabled; help text says “except 88E6060”, matching the separate legacy driver.
- Study notes: use this file together with the Makefile to understand which source files are always present versus gated by `PTP` and `LEDS`.
