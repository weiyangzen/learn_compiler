# Research: sources/bpf-next/drivers/char/hw_random/geode-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/geode-rng.c`
- Purpose: AMD Geode LX RNG driver discovered via PCI but operating through memory-mapped AES/RNG registers.
- Important symbols: `geode_rng_data_present()`, `geode_rng_data_read()`, global `geode_rng`, PCI scan at module init.
- Dependencies: PCI ID `PCI_DEVICE_ID_AMD_LX_AES`, BAR0 ioremap, hwrng core.
- Integration role: Old-style singleton provider using `.data_present/.data_read`.
- Risks: No PCI driver binding, so discovery happens only once at module init; hardcoded `ioremap` length `0x58`; no devm/resource-managed cleanup.
- Study notes: Presence polling is short and fixed at 20 x 10 µs.
