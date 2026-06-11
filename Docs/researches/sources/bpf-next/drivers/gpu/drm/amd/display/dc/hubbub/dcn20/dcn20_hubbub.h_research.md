# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.h`
- Purpose: extends the DCN1 HUBBUB declarations for DCN2 VM registers, masks, and runtime state.
- Important symbols: `struct dcn20_hubbub` adds `num_vmid`, `vmid[16]`, `detile_buf_size`, buffer sizing fields, and an SDPIF-rate-limit flag; `HUBBUB_REG_LIST_DCN20` and `HUBBUB_MASK_SH_LIST_DCN20` add VM/system-aperture coverage.
- Dependencies: includes `dcn10_hubbub.h` and `dcn20_vmid.h`.
- Integration role: shared header for DCN2+ HUBBUB implementations in this subset.
- Risks/study notes: several fields are declared here but not exercised in the visible `.c` subset, so later generations likely consume more of this struct.
