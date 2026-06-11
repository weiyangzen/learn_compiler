# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mca_v3_0.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mca_v3_0.c`
- Purpose: MCA/RAS glue for MP0, MP1, and MPIO blocks on MCA `3.0`.
- Important symbols: SMN status-address constants `smnMCMP0_STATUST0`, `smnMCMP1_STATUST0`, `smnMCMPIO_STATUST0`; shared matcher `mca_v3_0_ras_block_match()`; exported block objects `mca_v3_0_mp0_ras`, `mca_v3_0_mp1_ras`, `mca_v3_0_mpio_ras`.
- Dependencies: `amdgpu_ras`, `amdgpu_mca`, and the generic helper `amdgpu_mca_query_ras_error_count()`.
- Integration role: wraps fixed SMN registers in `amdgpu_ras_block_hw_ops` so higher RAS code can query error counts per MCA block/sub-block.
- Risks: no error-address support is provided; only count queries are implemented. Matching is strict on block plus `sub_block_index`, so callers must populate those fields correctly.
- Study notes: very small file; useful mainly to see how block-local RAS objects are instantiated.
