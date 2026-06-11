# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.c`
- Purpose: shared helper code for MT8186 machine drivers using MT6366/MT6358-family audio setups.
- Important symbols: `mt8186_mt6366_init()` sets MTKAIF protocol 1 on the codec side, stores the choice in `afe_priv`, and syncs DAPM; `mt8186_mt6366_card_set_be_link()` rewrites a BE link’s codec description from a DT node when the link name matches.
- Dependencies: `mt6358.h`, AFE platform helpers, SOC core APIs such as `snd_soc_rtdcom_lookup()` and `snd_soc_of_get_dai_link_codecs()`.
- Integration role: used by the machine driver to avoid duplicating protocol and legacy-DT backend-link wiring logic.
- Risks: MTKAIF protocol is hardcoded to `MT6358_MTKAIF_PROTOCOL_1`; backend link replacement depends on exact `link->name` string matches and a non-null child node.
- Study notes: this file is tiny but important because it is the only visible place where the machine driver and codec protocol state are synchronized.
