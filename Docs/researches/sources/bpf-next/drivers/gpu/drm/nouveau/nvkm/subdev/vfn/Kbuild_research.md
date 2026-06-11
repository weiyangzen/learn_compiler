# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/Kbuild

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/Kbuild`
- Purpose: build manifest for VFN/usermode doorbell subdevice support.
- Important symbols/deps: includes base, user object, Volta/Turing/Ampere variants, and `r535` GSP-RM adapter.
- Integration/risk/study notes: presence of both hardware-native and RM-mediated implementations signals a split control path depending on firmware ownership.
