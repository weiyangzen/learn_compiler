# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-interconnection.h

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-interconnection.h`
- Purpose: symbolic index table for the MT8189 audio interconnect matrix inputs.
- Important symbols: `I_ADDA_UL_CH*`, `I_DMIC*`, `I_DL*`, `I_PCM_0_CAP_CH*`, `I_I2SIN*`, and `I_SRC_*` define the bit positions used by the many `SOC_DAPM_SINGLE_AUTODISABLE()` entries in the DAI and memif files.
- Configuration pattern: indices are grouped by hardware register bank ranges using offsets `I_32_OFFSET`, `I_64_OFFSET`, `I_128_OFFSET`, and `I_192_OFFSET`, matching the split register layout used by the connection macros such as `AFE_CONN018_0`, `AFE_CONN018_1`, etc.
- Integration role: this header is pure shared metadata; it is the glue that makes the DAPM mixer declarations in the other MT8189 audio files readable.
- Risks: because everything is numeric macro data, any off-by-one or wrong-source typo in consumers is hard to detect at compile time.
- Study notes: use this header as the legend when checking mixer tables elsewhere; it does not describe outputs, only input selector values.
