# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/Kbuild`
- Purpose: build manifest for GSP support.
- Important symbols/configuration: builds generic core (`base.o`, `fwsec.o`), chipset backends (`gv100`, `tu102`, `tu116`, `ga100`, `ga102`, `gh100`, `ad102`, `gb100`, `gb202`), and includes the RM subtree.
- Dependencies/integration: this is the top-level composition point for firmware-managed GPU support.
- Risks/study notes: presence of both pre-RM and RM-heavy paths suggests broad generation coverage with divergent behavior.
