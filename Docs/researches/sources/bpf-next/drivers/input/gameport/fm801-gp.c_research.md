# Research: sources/bpf-next/drivers/input/gameport/fm801-gp.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/gameport/fm801-gp.c`
- Purpose: PCI gameport driver for ForteMedia FM801, with optional cooked joystick reads.
- Important symbols: `struct fm801_gp`, `fm801_gp_cooked_read()`, `fm801_gp_open()`, `fm801_gp_probe()/remove()`, `HAVE_COOKED`.
- Dependencies: PCI core, I/O port access, gameport core APIs, reserved 0x10-byte region.
- Integration role: registers a gameport whose raw access comes from default handlers and whose cooked mode can directly decode four axes and four buttons from FM801 registers.
- Risks/study notes: `fm801_gp_remove()` calls `release_resource()` rather than `release_region()`, so resource-management conventions are worth checking against the rest of the tree; `HAVE_COOKED` is compile-time local, not Kconfig-driven.
