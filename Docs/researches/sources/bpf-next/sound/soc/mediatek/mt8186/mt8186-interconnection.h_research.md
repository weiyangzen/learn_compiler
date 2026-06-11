# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-interconnection.h

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-interconnection.h`
- Purpose: defines symbolic input-port indices for the MT8186 audio interconnect matrix.
- Important symbols: `I_*` macros for DL/UL memifs, I2S endpoints, PCM capture taps, gain outputs, SRC outputs, and TDM inputs; `I_32_OFFSET` marks signals that live in the secondary `_1` connection-register bank.
- Dependencies: consumed by DAPM mixer switch declarations across the MT8186 DAI sources.
- Integration role: this header is the glue between human-readable source names (`DL1_CH1`, `GAIN2_OUT_CH2`, `CONNSYS_I2S_CH1`) and the bit positions used in `AFE_CONN*` registers.
- Risks: there is no type safety around “which `AFE_CONNx` register bank matches which index”; some names intentionally share numeric values (`I_DL12_CH3`/`I_DL12_CH4` reuse earlier slots), so reviewers must treat them as encoding aliases rather than unique wires.
- Study notes: the split between plain indices and `>= 32` offsets explains why many source files mix `AFE_CONNxx` and `AFE_CONNxx_1` registers for a single logical widget.
