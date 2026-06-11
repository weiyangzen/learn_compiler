# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head827d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head827d.c`
- Purpose: `827d` head variant reusing most `507d` logic but switching cursor/core/LUT context-DMA programming to `827d` registers.
- Key details: `head827d_curs_set/clr()`, `head827d_core_set()`, and `head827d_olut_set/clr()` add explicit context DMA object binding. Integration role: extends older functional model to hardware that separates object handles more explicitly. Study note: mode/view/base/ovly/dither/procamp remain inherited unchanged.
