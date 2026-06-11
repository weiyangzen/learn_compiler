# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/Kbuild

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/Kbuild`
- Purpose: build manifest for instance-memory backends.
- Important symbols/config: includes `base.o` plus `nv04`, `nv40`, `nv50`, `gk20a`, and `gh100`.
- Dependencies: kbuild.
- Integration role: shows instmem is split by major memory architecture generations.
- Risks: no visible r570-specific file here; newer support likely reuses existing or r535-linked code.
- Study notes: `gh100.o` is the only NVIDIA-2025-stamped file in this subset.
