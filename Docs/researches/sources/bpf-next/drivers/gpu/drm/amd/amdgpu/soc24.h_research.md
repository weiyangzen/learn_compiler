# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc24.h`
- Purpose: minimal declarations for SOC24 common support.
- Important symbols/configuration: `soc24_common_ip_block`, `soc24_grbm_select`.
- Dependencies: same public dependency pattern as `soc21.h`.
- Integration role: exposes the family-common IP block and GRBM selector to other source files.
- Risks: API surface is tiny; the main hazard is mixing this family’s selector with the wrong register definitions.
- Study notes: header is intentionally thin because almost all policy lives in `soc24.c`.
