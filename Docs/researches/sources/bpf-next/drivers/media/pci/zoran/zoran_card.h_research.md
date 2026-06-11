# Research: sources/bpf-next/drivers/media/pci/zoran/zoran_card.h

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran_card.h`
- Purpose: small shared declarations for the board/probe layer.
- Important symbols/config: `BUZ_MAX` caps supported cards at 4; exports `zoran_template`, JPEG settings helpers, video release hook, and the `zr36016_write()` helper used across files.
- Dependencies/integration: included by card/device/driver code.
- Risks: the fixed `BUZ_MAX` limit is enforced in probe and can reject additional devices.
- Study notes: mostly a boundary/header hygiene file.
