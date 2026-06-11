# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgf100.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgf100.c`
- Purpose: baseline Fermi/Kepler-style VMM implementation for GF100-class MMUs: PTE/PDE encoding, flush/invalidate, map validation, join/new helpers.
- Important symbols: `gf100_vmm_pgt_*` map/unmap page tables; `gf100_vmm_pgd_pde` emits dual-half PDEs; `gf100_vmm_valid` parses `if900d` map args, aperture/kind/compression state into `map->type/ctag/next`; `gf100_vmm_16` and `_17` select 64KiB vs 128KiB big-page layouts; `gf100_vmm_new_()` chooses func by `fb->page`.
- Dependencies: `vmm.h` iterator/macros, `nvkm_memory_target()`, LTC tag allocation/clear, FB page-size probe, timer/MMU mutex and register access, `nvif_unpack()` ABI structs.
- Integration role: common implementation reused directly or by composition in `gk104`, `gm200`, `gp100` descendants; exports shared helpers like `gf100_vmm_pgt_unmap`, `gf100_vmm_aper`, `gf100_vmm_part`, `gf100_vmm_join_`.
- Risks: lots of bitfield packing is generation-specific; compression handling mutates `map->type/ctag/next` in-place and depends on sparse capability heuristics (`gm20x` test); invalidate uses magic MMU registers and timeouts with minimal recovery.
