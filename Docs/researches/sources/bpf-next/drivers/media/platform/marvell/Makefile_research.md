# Research: sources/bpf-next/drivers/media/platform/marvell/Makefile

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/marvell/Makefile`
- Purpose: build composition for Marvell camera drivers.
- Important symbols: `cafe_ccic.o` is linked from `cafe-driver.o` plus shared `mcam-core.o`; `mmp_camera.o` is linked from `mmp-driver.o` plus the same core.
- Integration role: makes `mcam-core.c` a shared implementation unit for both PCI and platform-device frontends.
- Study notes: the split is clear: platform-specific probe/power/IRQ in frontend files, generic capture logic in `mcam-core`.
