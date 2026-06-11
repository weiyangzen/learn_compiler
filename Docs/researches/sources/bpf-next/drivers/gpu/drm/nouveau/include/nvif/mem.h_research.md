# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mem.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mem.h`
Declares the runtime `nvif_mem` wrapper with type/page/address/size and constructors for typed allocations and mapped memory. It depends on `mmu.h`, integrates above the `if000a/if500b/if900b` ABIs, and risks are mainly around selecting the right memory type/page for the target object.
