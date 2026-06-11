# Research: sources/bpf-next/sound/soc/intel/boards/sof_cs42l42.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_cs42l42.c`
- Purpose: SOF machine driver for Cirrus CS42L42 headset codec with optional Maxim speaker amp.
- Important symbols/config: `sof_cs42l42_init()/exit()` attach/detach headset jack and 4 button mappings; `sof_cs42l42_hw_params()` uses `sof_dai_get_bclk()` and sets codec sysclk directly; `sof_card_dai_links_create()` delegates generic link creation then patches the codec BE to `cs42l42_component` and the amp BE to MAX98357A or MAX98360A helpers.
- Dependencies/integration: Uses `sof_board_helpers` for topology construction and `sof_maxim_common` for speaker amps. `board_ids[]` encode SSP port, HDMI-count, and BT-offload quirks for GLK/JSL/ADL/RPL/MTL variants.
- Risks/study notes: `GLK_LINK_ORDER` overrides generic ordering because GLK only uses one DMIC BE. The driver assumes `ctx->codec_link`/`ctx->amp_link` were created by helpers; failure to match detected hardware types yields `-EINVAL`.
