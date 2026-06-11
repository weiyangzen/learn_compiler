# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/vmm.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/vmm.c`
- Purpose: wires nvkm VMM/MMU objects to RM/GSP-managed VASpaces.
- Important symbols: `r535_mmu_vaspace_new`, `r535_mmu_vaspace_del`, `r535_mmu_promote_vmm`, `r535_mmu_new`.
- Dependencies: nvkm MMU/VMM internals, `nvrm/vmm.h`, RM alloc/control helpers, `SPLIT_VAS_SERVER_RM_MANAGED_VA_*` constants.
- Integration role: allocates RM VASpace objects, mirrors server-reserved PDEs for non-external VM, or binds an external page directory for promoted VM spaces.
- Risks: assumes a 512 MiB reserved range at exactly 4 GiB and walks nvkm page-table descriptors manually; mismatch between host page-table topology and RM expectations would be severe.
- Study notes: there are two modes: internal RM-managed VASpace with copied reserved PDEs, and external VASpace where RM consumes host page-directory state directly.
