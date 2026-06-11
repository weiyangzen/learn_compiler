# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.h`
- Purpose: public interface and constants for Komeda color-management helpers.
- Important symbols/configuration: coefficient count/precision constants such as `KOMEDA_N_YUV2RGB_COEFFS`, `KOMEDA_N_GAMMA_COEFFS`, `KOMEDA_N_CTM_COEFFS`; three exported helper prototypes.
- Dependencies/integration: included by pipeline and D71 code to size state arrays and call conversion helpers.
- Risks/study notes: constant sizes are part of the internal contract between generic state builders and D71 register writers.
