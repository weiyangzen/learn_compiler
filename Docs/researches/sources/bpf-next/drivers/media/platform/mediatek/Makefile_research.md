# Research: sources/bpf-next/drivers/media/platform/mediatek/Makefile

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/Makefile`
- Purpose: umbrella Makefile for MediaTek media platform subdirectories.
- Important symbols: unconditional `obj-y +=` entries for `jpeg/`, `mdp/`, `vcodec/`, `vpu/`, `mdp3/`; actual enablement is controlled inside each subdir.
- Integration role: descends into all MediaTek media subtrees during build.
- Study notes: driver selection is deferred to each child Makefile/Kconfig pair.
