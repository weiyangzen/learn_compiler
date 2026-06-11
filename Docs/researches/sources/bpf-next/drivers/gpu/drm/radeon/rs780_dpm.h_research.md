# Research: sources/bpf-next/drivers/gpu/drm/radeon/rs780_dpm.h

Source group: `group-001793-1815ed217bec`
Grouped report: `Docs/researches/groups/group-001793-1815ed217bec_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rs780_dpm.h`
- Purpose: RS780 DPM private types and magic defaults. It defines voltage-level enums, per-device `igp_power_info`, per-state `igp_ps`, and many default constants used to program FVTHROT timing, feedback-div ranges, PWM ranges, and fallback UVD clocks.
- Important symbols: `enum rs780_vddc_level`, `struct igp_power_info`, `struct igp_ps`, `RS780_CGFTV_DFLT`, `RS780_FVTHROT*_*_DFLT`, `RS780_SLOWCLKFEEDBACKDIV_DFLT`, `RS780_DEFAULT_VCLK_FREQ`, `RS780_DEFAULT_DCLK_FREQ`.
- Dependencies/integration: consumed almost entirely by `rs780_dpm.c`; values are written into `rs780d.h` registers and used during ATOM PowerPlay parsing and debug reporting.
- Risks/study notes: nearly all values are opaque hardware constants, so correctness depends on matching the target ASIC/device ID. The file encodes both RS780 and RS880 variants, which is compact but easy to misuse if family checks drift.
