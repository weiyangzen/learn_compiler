# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc97b.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/pushc97b.h`
Same pattern as `pushc37b.h`, but for `NVC97B`. It exposes method packet encoding through `PUSH_HDR()` and generic `PUSH_MTHD_*` hooks, integrating the class with the common pushbuilder layer. Risk is mostly maintenance duplication across very similar packet wrappers.
