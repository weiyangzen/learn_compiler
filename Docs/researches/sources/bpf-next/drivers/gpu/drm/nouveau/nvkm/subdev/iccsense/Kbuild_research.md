# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/Kbuild

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/Kbuild`
- Purpose: build manifest for ICC/power-sense support.
- Important symbols/config: includes only `base.o` and `gf100.o`.
- Dependencies: kbuild.
- Integration role: enables a single generic implementation plus one frontend constructor.
- Risks: narrow build surface indicates the feature is mostly BIOS/I2C driven rather than per-chip coded.
- Study notes: unlike I2C, this subsystem has very little generation fan-out.
