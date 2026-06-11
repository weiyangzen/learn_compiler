# Research: sources/bpf-next/drivers/net/dsa/hirschmann/Kconfig

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/Kconfig`
- Purpose: build-time option for the Hirschmann Hellcreek TSN DSA driver.
- Important symbols/config:
  `CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK` is tristate, depends on `NET_DSA`, `PTP_1588_CLOCK`, `LEDS_CLASS`, `NET_SCH_TAPRIO`, and `HAS_IOMEM`, and selects `NET_DSA_TAG_HELLCREEK`.
- Dependencies: explicitly reflects the driver’s hardware timestamping/PTP, LED, and taprio/Qbv requirements.
- Integration role: enables the Hellcreek object build and ensures its subsystem prerequisites are present.
- Risks: none in code flow, but the dependency list shows the driver is not a minimal Ethernet switch; TSN/PTP support is fundamental.
- Study notes: the Kconfig dependencies map directly onto functionality implemented in `hellcreek.c`, `hellcreek_ptp.c`, and `hellcreek_hwtstamp.c`.
