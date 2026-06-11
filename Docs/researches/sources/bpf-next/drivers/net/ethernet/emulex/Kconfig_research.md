# Research: sources/bpf-next/drivers/net/ethernet/emulex/Kconfig

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/Kconfig`
- Purpose: top-level Kconfig menu for Emulex Ethernet drivers.
- Important symbols/config:
  - `NET_VENDOR_EMULEX`: vendor gate, `bool`, default `y`, depends on `PCI`.
  - Includes `drivers/net/ethernet/emulex/benet/Kconfig` when enabled.
- Dependencies: Kconfig only; no code symbols.
- Integration role: exposes the Emulex submenu in kernel configuration and acts as the parent guard for benet options.
- Risks: none in code terms; main impact is build visibility.
- Study notes: this file is purely configuration plumbing. Actual driver selection happens in the sourced benet Kconfig.
