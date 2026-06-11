# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v5_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v5_0.h`
Purpose: MMSCH v5.0 init-table/command ABI. Important symbols: version and mailbox constants carried forward; `mmsch_v5_0_init_header` holds `vcn0` and two arrays of five MJPEG decode tables; command structs and emit macros remain the same pattern as v4. Dependencies: `amdgpu_vcn.h`, caller-local emission variables. Integration role: latest visible scheduler table format in this subset, reflecting more MJPEG engines/partitions. Risks: repeated macro pattern still hides required setup and command-type initialization; ABI consumers must match exact table counts. Study notes: main visible delta from v4.0.3 is array size growth from four to five per MJPEG bank.
