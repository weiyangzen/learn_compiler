# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv04.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv04.c`
- Purpose: earliest NV04-style host-only VMM with 32-bit PTEs.
- Important symbols: `nv04_vmm_pgt_pte()` writes `PRESENT|RW` entries at `8 + ptei*4`; `nv04_vmm_valid()` only accepts versionless `if000d` args; `nv04_vmm_new()` initializes PD header words (`PCI, RW, PT, !LN`) and limit.
- Dependencies: `nvif/unpack.h`, generic `nvkm_vmm_new_()`, `vmm.h` iterator macros.
- Integration role: foundational constructor for legacy VMMs and reused by later NV4x/NV50 constructors.
- Risks: hard-coded `PAGE_SHIFT == 12` fast path; almost no argument validation beyond version check; legacy PD header layout is magic-number driven.
