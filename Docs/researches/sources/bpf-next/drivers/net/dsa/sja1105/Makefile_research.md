# Research: sources/bpf-next/drivers/net/dsa/sja1105/Makefile

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/Makefile`
- Purpose: build manifest for the SJA1105 driver objects.
- Important symbols/configuration: base `sja1105-objs` includes SPI, main, MDIO, flower, ethtool, devlink, clocking, static config, and dynamic config objects; optional object files are conditionally appended for PTP, TAS, and VL based on Kconfig symbols.
- Dependencies: mirrors the Kconfig feature split and assumes `CONFIG_NET_DSA_SJA1105` produces a single `sja1105.o` composite object.
- Integration role: defines the compilation/link composition of the driver, making feature gating explicit at file granularity.
- Risks: optional subsystems are hard-separated by translation unit, so missing config symbols remove code entirely rather than leaving runtime stubs.
- Study notes: useful for orienting where capabilities declared in `sja1105.h` are actually implemented.
