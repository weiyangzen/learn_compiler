# Research: sources/bpf-next/drivers/net/wan/framer/pef2256/pef2256-regs.h

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/framer/pef2256/pef2256-regs.h`
- Purpose: register and bitfield definitions for the Lantiq/Infineon PEF2256 (FALC56) framer.
- Important symbols/config: register offsets (`PEF2256_*`), version IDs (`VSTR`, `WID`), line/system/framing control fields (`FMR*`, `LIM*`, `SIC*`, `CMR*`, `GCR`), interrupt registers/masks, and split-field helpers for system/data rates.
- Dependencies: `linux/bitfield.h` macros are used heavily for compile-time field composition.
- Integration role: this is the hardware contract used by `pef2256.c` to program E1 mode, LOS/AIS detection, clocks, line interface, and interrupt handling.
- Risks: several fields differ by chip revision (`1.2` vs `2.x`), and some logical fields span multiple registers (`SSD` across `FMR1` and `SIC1`), so misprogramming version-specific sequences is easy.
- Study notes: the header encodes the datasheet structure cleanly; focus on `FMR1/FMR2`, `LIM*`, `SIC*`, `CMR*`, `GCR`, `GIS/ISR*`, and revision detection if tracing bring-up.
