# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v4_0_3.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v4_0_3.h`
Purpose: specialized init-header layout for MMSCH v4.0.3. Important symbols: `struct mmsch_v4_0_3_init_header` containing one `vcn0` table plus two arrays of four MJPEG decode table descriptors. Dependencies: reuses `mmsch_v4_0_table_info` via `mmsch_v4_0.h`. Integration role: chip-specific variant of the v4 command-table header without redefining the underlying command ABI. Risk/study note: only the init header changes here; command emission semantics must come from `mmsch_v4_0.h`, so consumers need to combine both headers correctly.
