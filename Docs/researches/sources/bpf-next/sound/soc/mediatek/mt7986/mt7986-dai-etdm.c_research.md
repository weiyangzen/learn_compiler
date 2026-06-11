# Research: sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-dai-etdm.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-dai-etdm.c`
Implements the ETDM backend DAI for MT7986, including DAPM routing between `I032/I033` and `I150/I151`, clock gating in startup/shutdown, format negotiation in `set_fmt`, register programming in `mtk_dai_etdm_config()`, and symmetric trigger enable/disable of both RX and TX engines. Key symbols are `struct mtk_dai_etdm_priv`, ETDM/AFE sample-rate transforms, `get_etdm_wlen()`, `get_etdm_ch_fixup()`, and the register fields in `ETDM_*_CON*`. Dependencies are the MT7986 private `dai_priv[]` slot, bulk clock array, and regmap macros from `mt7986-reg.h`. Risks: `set_fmt()` allocates a new private struct on every call and stores inversion/master/slave flags, but `mtk_dai_etdm_config()` never applies `bck_inv`, `lrck_inv`, or `slave_mode`; `hw_params()` only accepts a subset of the rates advertised by `MTK_ETDM_RATES` (rejects 11.025/22.05/44.1/88.2/176.4 kHz).
