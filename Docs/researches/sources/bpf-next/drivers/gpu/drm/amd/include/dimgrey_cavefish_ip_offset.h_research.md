# Research: sources/bpf-next/drivers/gpu/drm/amd/include/dimgrey_cavefish_ip_offset.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/dimgrey_cavefish_ip_offset.h`
- Purpose: newer ASIC-specific IP base-offset map for Dimgrey Cavefish, analogous to the Skillfish header but with more address spaces and instances.
- Important symbols/configuration: `MAX_INSTANCE 7`, `MAX_SEGMENT 6`; `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO0_BASE`, `DCN_BASE`, `DPCS_BASE`, `UMC_BASE`, `VCN0_BASE`, etc. Compared with Skillfish, many IPs carry additional segment values such as `0x0240...`, `0x00DC...`, or `0x04040000`, suggesting multiple apertures/address domains per IP.
- Dependencies/integration: standalone header consumed by AMDGPU/DRM ASIC code that needs fixed MMIO base mappings before or alongside runtime discovery. `DCN_BASE` and `DPCS_BASE` share identical segment sets, which likely matters to display-side users.
- Risks: same duplication risk as other generated offset headers, amplified by larger tables. `DCN_BASE` and `DPCS_BASE` intentionally alias today but could diverge later. The unannotated `struct IP_BASE_INSTANCE` lacks `__maybe_unused`, so unused-data warnings depend on consumer context and compiler behavior.
- Study notes: `UMC_BASE` is the best example of multiple populated instances; `NBIO_BASE` shows the fullest segment population. Comparing this file with the Skillfish variant highlights how later ASICs expanded segment count and address-space richness.
