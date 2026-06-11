# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/Kbuild

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/Kbuild`
- Purpose: build manifest for the r570 GSP/RM subset.
- Important symbols: object list for `rm.o`, `gsp.o`, `client.o`, `fbsr.o`, `disp.o`, `fifo.o`, `gr.o`, `ofa.o`.
- Dependencies: Kbuild only.
- Integration role: declares which r570 modules are compiled into `nvkm-y`; shows r570 is a separate generation layer alongside r535.
- Risks: visible list omits some possible peers (for example NVDEC/NVENC/NVJPG), so either they are inherited elsewhere or not present in this subset.
- Study notes: useful as a quick map of the implemented r570 surface in the prompt.
