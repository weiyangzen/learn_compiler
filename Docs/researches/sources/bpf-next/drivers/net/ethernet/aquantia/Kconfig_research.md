# Research: sources/bpf-next/drivers/net/ethernet/aquantia/Kconfig

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/Kconfig`
- Purpose: build-time enablement for the Aquantia/Marvell Atlantic driver family.
- Important symbols: `NET_VENDOR_AQUANTIA` is the menu gate; `AQTION` is the actual driver tristate; `depends on PCI` and `depends on MACSEC || MACSEC=n` make MACsec support optional but compatible.
- Integration role: this is the top-level kernel config entry that causes `drivers/net/ethernet/aquantia/` to appear and, if enabled, builds the Atlantic PCI driver.
- Study notes: there is no per-chip granularity here; one `AQTION` switch covers the Atlantic subtree.
