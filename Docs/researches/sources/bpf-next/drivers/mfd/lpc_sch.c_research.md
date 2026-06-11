# Research: sources/bpf-next/drivers/mfd/lpc_sch.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/lpc_sch.c`
Purpose: MFD driver for Intel Poulsbo SCH / Tunnel Creek / Centerton / Quark LPC bridge, exposing SMBus, GPIO, and watchdog regions.

Important symbols/configuration:
- `sch_chipset_info[]` defines which I/O windows exist and their sizes per chipset.
- `lpc_sch_get_io()` reads decode registers and converts enabled PCI config values into `struct resource`.
- `lpc_sch_populate_cell()` allocates a one-resource `mfd_cell` dynamically for each function.
- Probe builds up to three cells: `isch_smbus`, `sch_gpio`, `ie6xx_wdt`.

Dependencies/integration:
- Depends on PCI and MFD.
- Uses `ignore_resource_conflicts = true` for cells.
- Device IDs directly map to chipset behavior via `lpc_sch_ids[]`.

Risks:
- Disabled decode registers are only warned about; absent blocks are skipped.
- No explicit child IRQ setup here, only I/O resource propagation.
- Uses stack-allocated `lpc_sch_cells[3]` passed immediately to `mfd_add_devices()`, which is fine because the core copies what it needs, but worth remembering when reading lifecycle.

Study notes:
- Simpler cousin of `lpc_ich.c`: pure I/O window discovery with little chipset-specific branching.
- Good example of dynamically constructing MFD cells rather than static tables.
