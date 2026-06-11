# Research: sources/bpf-next/drivers/misc/open-dice.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/open-dice.c`
- Purpose: exposes a reserved-memory DICE blob through a misc device, lets users read its size, mmap the data, and trigger a wipe.
- Important symbols: `struct open_dice_drvdata`, `open_dice_wipe()`, `open_dice_read()`, `open_dice_write()`, `open_dice_mmap_prepare()`, platform probe/remove.
- Dependencies: reserved-memory lookup via DT, miscdevice, the newer `mmap_prepare`/`vm_area_desc` APIs, `devm_memremap`.
- Integration role: very small bridge between measured-boot firmware output and userspace consumers.
- Risks: wipe uses `MEMREMAP_WC` and zeroes the whole region under a mutex; readers/mappers are not synchronized against wipe beyond hardware memory coherence. Device naming uses a static index, so numbering is probe-order dependent.
- Study notes: mmap is intentionally read-only for shared mappings and marks pages `DONTCOPY`/`DONTDUMP` to reduce leakage.
