# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_ppsmc.h`
- Purpose: documented PPSMC map for SMU v14.0.0.
- Important symbols/config: split VCN0/VCN1 and JPEG0/JPEG1 messages; ISP tile and UMSCH control; VPE power/DPM messages; LSDMA toggles; MALL control/state; Z-state policy enum and mode-reset enum.
- Dependencies: mailbox-only header.
- Integration role: runtime PM/control protocol for SMU14 APU-style firmware with more decomposed media blocks.
- Risks: some command names are placeholders (`spare_0x17`, `spare_0x18`, `spare_0x20`) yet their numeric slots remain fixed. Tooling based on semantic command-name patterns will miss those.
- Study notes: compared with v13.0.4, the main evolution is finer media-block granularity and new memory-system controls (`MALL*`).
