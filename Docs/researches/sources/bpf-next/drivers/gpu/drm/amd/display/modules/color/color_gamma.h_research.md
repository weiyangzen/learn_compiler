# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.h`
Purpose: declarations and small data-model header for color gamma/tone-mapping code.

Important symbols/configuration: regamma ADL compatibility structs (`regamma_flags`, `regamma_ramp`, `regamma_coeff`, `regamma_lut`), HDR tone-mapping params (`struct hdr_tm_params`), calculation cache (`struct calculate_buffer`), and `translate_from_linear_space_args`; declares setup/precompute and public calculate functions.

Dependencies/integration: includes `color_table.h`; exports interfaces consumed by display/color programming code.

Risks: parameter naming in prototypes (`mapUserRamp`, `canRomBeUsed`) differs stylistically from C file but not semantically; comments mention Windows escape/API compatibility, so some layout expectations are ABI-relevant.

Study notes: the `calculate_buffer` exists to amortize expensive `pow` work across LUT regions.
