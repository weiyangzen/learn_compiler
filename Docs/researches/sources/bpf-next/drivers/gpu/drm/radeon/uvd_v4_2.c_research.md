# Research: sources/bpf-next/drivers/gpu/drm/radeon/uvd_v4_2.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v4_2.c`
- Purpose: UVD v4.2 resume-time memory-controller programming.
- Important symbols/configuration: firmware header-aware offset (`+0x200` when `fw_header_present`), same three cache windows, 40-bit address programming, and `UVD_GP_SCRATCH4 = max_handles` when new header format is used.
- Dependencies/integration: called by higher-level UVD init for CIK-era hardware; uses `cikd.h`.
- Risks: firmware layout depends on `fw_header_present`; wrong flag means wrong cache base. No validation beyond the caller-provided firmware metadata.
- Study notes: this is another small version delta file; the key change is new firmware packaging rather than new runtime control flow.
