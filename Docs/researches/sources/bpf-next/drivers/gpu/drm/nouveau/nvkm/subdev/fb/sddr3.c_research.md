# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr3.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr3.c`
- Purpose: DDR3 equivalent of the DDR2 MR encoder, including CWL handling.
- Important symbols: `ramddr3_cl`, `ramddr3_wr`, `ramddr3_cwl`; `nvkm_sddr3_calc()` updates `mr[0]`, `mr[1]`, and `mr[2]`.
- Dependencies/integration: consumes BIOS timing version `0x10` or `0x20`; relies on existing MR bits for some ODT recovery on v0x20.
- Risks/study notes: returns `-ENOSYS` if old timing headers do not expose CWL; translation tables are incomplete by design and reject unknown encodings.
