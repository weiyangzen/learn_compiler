# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmtu102.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmtu102.c`
- Purpose: Turing TU102 VMM specialization mainly replacing the flush path.
- Important symbols: `tu102_vmm_flush()` programs BAR2 PDB into `0xb830a0/0xb830a4`, writes invalidate command to `0xb830b0`, and optionally forces `ALL PDB` when BAR is referenced; `tu102_vmm` otherwise reuses GV100/GP100 pieces.
- Dependencies: timer wait helper, GV100 join path, GP100 descriptors/methods.
- Integration role: flush-policy adapter for Turing and reused by GH100 via function pointer.
- Risks: comment marks `ALL PDB` as a hack; behavior depends on `vmm->rm.bar2_pdb` being prepopulated elsewhere.
