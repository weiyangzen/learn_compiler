# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv41.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv41.c`
- Purpose: NV41 variant with a different 32-bit PTE encoding and explicit MMU flush register sequence.
- Important symbols: `nv41_vmm_pgt_pte()` shifts addresses by 7 and increments by `0x20`; `nv41_vmm_flush()` toggles `0x100810` under the MMU mutex until completion.
- Dependencies: `subdev/timer.h` for timeout loop, legacy NV04 validation/new path.
- Integration role: legacy chipset specialization where only entry format and flush mechanism differ.
- Risks: register protocol is entirely magic constants; no error logging on timeout path.
