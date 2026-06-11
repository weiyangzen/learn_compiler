# Research: sources/bpf-next/sound/soc/qcom/storm.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/storm.c`
- Purpose: minimal machine driver for the IPQ806x-based Google Storm board with a single CPU<->codec link.
- Key symbols: `storm_ops_hw_params()` computes sysclk as `rate * bitwidth * 2 * STORM_SYSCLK_MULT` and programs the CPU DAI; `storm_parse_of()` resolves `cpu` and `codec` phandles.
- Integration: one statically defined DAI link named `"Primary"`; card name comes from DT property `qcom,model`; compatible is `"google,storm-audio"`.
- Dependencies: generic ASoC core only; no Qualcomm DSP helpers here.
- Risks / study notes: assumes stereo (`* 2`) and an I2S-master CPU; platform/cpu share the same OF node; no explicit format constraints beyond whatever linked DAIs provide.
