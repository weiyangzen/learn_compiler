# Research: sources/bpf-next/drivers/input/gameport/lightning.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/gameport/lightning.c`
- Purpose: ISA driver for the PDPI Lightning 4 gamecard, exposing up to eight logical gameports across primary/secondary cards.
- Important symbols: low-level command constants (`L4_SELECT_*`, `L4_CMD_*`), calibration helpers (`l4_getcal`, `l4_setcal`, `l4_calibrate`), per-port read/open handlers, static `l4_ports[8]`.
- Dependencies: direct port I/O at fixed port `0x201`, gameport core, ISA region reservation.
- Integration role: probes up to two cards in `l4_init()`, creates four logical gameports per card, and registers them with cooked read/calibration support.
- Risks/study notes: probe and command sequencing are timing-sensitive and busy-bit based; module exit restores calibration constants before unregistering; because ports are preallocated in a static array, teardown assumptions are simple but rigid.
