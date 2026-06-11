# Research: sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.c`
- Purpose: Central helper layer for many Intel SOF machine drivers; dynamically builds BE DAI links for codecs, amps, DMIC, HDMI, BT offload, HDMI-in, and HDA external codecs.
- Important symbols/config: `sof_intel_board_card_late_probe()` centralizes HDMI control creation; `dmic_init()`/`hda_init()` add reusable DAPM controls/routes; `set_*_link()` family allocates and fills `snd_soc_dai_link` objects; `calculate_num_links()` and `sof_intel_board_set_dai_link()` implement dynamic link creation from `sof_card_private`; `sof_intel_board_get_ctx()` infers codec/amp types and board ports from ACPI and quirk bitfields.
- Dependencies/integration: Depends on `snd_soc_acpi_intel_detect_*`, Intel CPU-family helpers, `hda_dsp_common`, and bitfield macros from `sof_board_helpers.h`. Exported functions are namespace-scoped for reuse by board drivers.
- Risks/study notes: This file is the main policy engine; many drivers are thin wrappers over it. Correctness depends on `link_order_overwrite`/`link_id_overwrite` matching topology expectations. Platform component name is global static storage and is later rewritten by callers via `snd_soc_fixup_dai_links_platform_name()`.
