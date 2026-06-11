# Research: sources/bpf-next/sound/soc/intel/boards/skl_hda_dsp_generic.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/skl_hda_dsp_generic.c`
- Purpose: Generic SKL+ HDA/SOF machine driver that delegates most topology construction to `sof_board_helpers`.
- Important symbols/config: `skl_hda_get_board_quirk()` derives BT-offload SSP from `bt_link_mask`; `HDA_LINK_ORDER`/`HDA_LINK_IDS` override generic board-helper link ordering/IDs; `skl_hda_add_dai_link()` suppresses HDMI PCM links when iDisp is absent; `skl_set_hda_codec_autosuspend_delay()` finds `ehdaudio0D0` codec and sets power-save to 1000 ms.
- Dependencies/integration: Uses `sof_intel_board_get_ctx()`, `sof_intel_board_set_dai_link()`, `sof_intel_board_card_late_probe()`, plus SOF HDA macros from `../../sof/intel/hda.h`. Optional `cfg-dmics:%d` component string is emitted from `mach_params.dmic_num`.
- Risks/study notes: Link-order and BE-ID overrides couple this generic driver tightly to expected topology BE numbering. Autosuspend setup depends on codec name substring matching and only configures the first HDA codec found.
