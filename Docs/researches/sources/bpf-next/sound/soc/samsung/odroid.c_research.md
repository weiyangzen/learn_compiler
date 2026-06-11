# Research: sources/bpf-next/sound/soc/samsung/odroid.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/odroid.c`
Purpose: Odroid XU3/XU4 machine driver with two FE playback links feeding one BE mixer link, plus sample-rate coordination across active FEs. Key symbols: `struct odroid_priv`, `odroid_card_fe_hw_params()`, `odroid_card_be_hw_params()/trigger()`, `odroid_card_dais[]`, and `odroid_audio_probe()`. Dependencies/integration: parses CPU/codec DT children, may support one or two CPU DAIs for backward compatibility, uses clock handles from the CPU DAI node, and programs backend bus/audio clocks per sample rate. Risks/study notes: FE streams must agree on rate while BE is active; some compatibility routing is injected only when old DTS shapes are detected.
