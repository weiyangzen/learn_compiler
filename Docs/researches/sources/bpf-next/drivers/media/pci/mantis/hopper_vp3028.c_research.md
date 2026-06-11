# Research: sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.c`
- Purpose: board-specific frontend initialization for the Hopper VP-3028 DVB-T card.
- Important symbols: `hopper_vp3028_config` (`zl10353_config`), `vp3028_frontend_init`, exported `vp3028_config` (`mantis_hwconfig`).
- Dependencies: mantis GPIO/power helpers, ZL10353 frontend attach API, board reset/power pins.
- Integration role: supplies the hardware description and frontend bring-up callback consumed by the Hopper PCI driver.
- Risks: power/reset sequencing is timing-based with fixed sleeps; frontend attach failure returns `-1` rather than a standard errno in one path.
- Study notes: the file is narrowly focused; the real device integration happens when `hopper_cards.c` passes `&vp3028_config` through PCI `driver_data`.
