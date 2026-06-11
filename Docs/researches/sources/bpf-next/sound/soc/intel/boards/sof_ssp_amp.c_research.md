# Research: sources/bpf-next/sound/soc/intel/boards/sof_ssp_amp.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_ssp_amp.c`
- Purpose: SOF machine driver for amp-only SSP platforms, currently targeting RT1308 or CS35L41, with optional HDMI playback and HDMI-in.
- Important symbols/config: `SOF_HDMI_PLAYBACK_PRESENT` quirk bit gates iDisp playback links; `SSP_AMP_LINK_ORDER`/`SSP_AMP_LINK_IDS` force topology-specific BE ordering and fixed IDs; `sof_card_dai_links_create()` uses generic board-helper generation then patches only the amp BE via Cirrus or Realtek helper.
- Dependencies/integration: Relies on `sof_board_helpers`, `sof_realtek_common`, and `sof_cirrus_common`; probe disables DMIC links on non-Chromebook systems when firmware reports zero DMICs.
- Risks/study notes: If `ctx->ssp_mask_hdmi_in` is set, fixed BE IDs become mandatory to match topology. This driver does not create a headset codec link, so helper behavior is centered on amp/auxiliary links only.
