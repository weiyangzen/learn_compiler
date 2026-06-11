# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v4_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v4_0.h`
Purpose: MMSCH v4.0 command ABI with extra status/response constants and JPEG decode table support. Important symbols: version macros; ring-buffer flags `RB_ENABLED`/`RB4_ENABLED`; mailbox/engine-status constants like `MMSCH_VF_MAILBOX_RESP__FAILED_SMALL_CTX_SIZE`; `mmsch_v4_0_init_header` adds a `jpegdec` table alongside two VCN instances; command structs/macros match prior generations. Dependencies: `amdgpu_vcn.h` and the same caller-local macro conventions as v3. Integration role: binary table format for newer virtualization/media scheduler firmware. Risks: response constants imply firmware protocol dependency, but there is no type-safe API around them; macro-based emitters remain error-prone. Study notes: compare with v3.0 to see the scheduler ABI expand from VCN-only initialization to mixed VCN/JPEG setup.
