# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.c`
- Purpose: DP 2.x 128b/132b-specific training policy and sequence implementation.
- Important symbols: `dp_perform_128b_132b_link_training()` runs link-setting write, channel-EQ sequence, then CDS sequence; `decide_128b_132b_training_settings()` fills `link_training_settings`; `dp_decide_128b_132b_lttpr_mode()` chooses non-transparent LTTPR when repeaters exist.
- Dependencies: generic training helpers, legacy 8b/10b trainer for `legacy_dp2_lt`, PHY helpers, capability helpers, and DPCD register access.
- Integration role: plugged into generic training dispatch in `link_dp_training.c` whenever `link_rate` implies `DP_128b_132b_ENCODING`.
- Risks/study notes: training is sink-feedback-driven via `TX_FFE_PRESET_VALUE`; failure modes are more granular (`LT_FAILED`, max-loop, EQ timeout, CDS timeout); AUX read interval comes from dedicated DP2 register and can stretch to 256 ms.
