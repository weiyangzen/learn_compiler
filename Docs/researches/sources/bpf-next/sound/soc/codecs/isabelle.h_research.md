# Research: sources/bpf-next/sound/soc/codecs/isabelle.h

Source group: `group-004288-e21ad405429a`
Grouped report: `Docs/researches/groups/group-004288-e21ad405429a_research.md`

## `sources/bpf-next/sound/soc/codecs/isabelle.h`
- **Purpose:** Register map and bitfield header for the Isabelle codec.
- **Important symbols/config:** Defines the full register address set, interface format bits (`ISABELLE_AIF_FMT_MASK`, `ISABELLE_AIF_MS`), sample-width/rate encodings, and the `ISABELLE_CHIP_EN` power bit.
- **Dependencies:** Included by `isabelle.c`; no executable logic.
- **Integration role:** Supplies the symbolic ABI used by regmap and ASoC control declarations.
- **Risks:** Some interface constants are raw encoded values rather than pre-shifted masks, so callers must pair them correctly with `update_bits()`. `ISABELLE_MAX_REGISTER` is broad (`0xFF`) relative to the used register list.
- **Study notes:** The header is enough to map most control names in `isabelle.c` back to hardware registers.
