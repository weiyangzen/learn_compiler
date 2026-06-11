# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm200.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm200.c`
- Purpose: Maxwell GM200 VMM layer adding sparse encodings and runtime big-page selection.
- Important symbols: `gm200_vmm_pgt_sparse()` and `gm200_vmm_pgd_sparse()` mark sparse PTE/PDEs with `VOL`/`VOL_BIG`; `gm200_vmm_join_()` sets bit 11 when using 64KiB big pages; `gm200_vmm_new_()` parses `ifb00d` args and picks 16- or 17-bit big-page funcs.
- Dependencies: shared GF100/GK104 helpers, `nvif_unpack()` ABI for `gm200_vmm_v0`.
- Integration role: bridge generation between GF100 mapping format and Pascal/Turing descendants; exported descriptor arrays are reused by `gm20b`.
- Risks: constructor behavior differs between `*_new()` and `*_new_fixed()`; sparse semantics are distinct from invalid semantics; page-layout choice becomes ABI-visible through `bigpage`.
