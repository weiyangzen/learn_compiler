# Research: sources/bpf-next/drivers/net/ethernet/xircom/Kconfig

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xircom/Kconfig`
- Purpose/integration: vendor gate for Xircom Ethernet drivers under PCMCIA; `NET_VENDOR_XIRCOM` is just a menu switch and `PCMCIA_XIRC2PS` controls the actual 16-bit PCMCIA driver build.
- Important symbols/config: `NET_VENDOR_XIRCOM` defaults `y` but depends on `PCMCIA`; `PCMCIA_XIRC2PS` is tristate and also requires `HAS_IOPORT`, matching the driver’s heavy port-I/O implementation.
- Study notes/risks: build-time surface is intentionally tiny; no hidden selects besides direct dependency gating, so runtime capability depends almost entirely on the legacy PCMCIA stack being enabled.
