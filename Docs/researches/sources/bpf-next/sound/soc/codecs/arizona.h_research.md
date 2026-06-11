# Research: sources/bpf-next/sound/soc/codecs/arizona.h

Source group: `group-004272-dd89cbd746c0`
Grouped report: `Docs/researches/groups/group-004272-dd89cbd746c0_research.md`

## `sources/bpf-next/sound/soc/codecs/arizona.h`
- Purpose: public shared header for Arizona-class codecs. It defines clock/FLL IDs, mixer-control macros, private driver state structs, exported enums/controls, and prototypes for the shared implementation in `arizona.c`.
- Important symbols/config: `struct arizona_priv` is the main per-codec shared state block (ADSPs, clocks, DAI constraints, DVFS state, jack-detect state); `struct arizona_fll` carries FLL runtime configuration; macros like `ARIZONA_MUX_ENUMS`, `ARIZONA_DSP_WIDGETS`, `ARIZONA_EQ_CONTROL`, and `ARIZONA_LHPF_CONTROL` generate repetitive ASoC widgets/controls.
- Dependencies/integration: includes `linux/mfd/arizona/core.h`, `sound/soc.h`, and `wm_adsp.h`; the inline notifier helpers register against `arizona->notifier`, so consumers can subscribe to shared events without knowing notifier internals.
- Risks: many macros expand into static objects and assume exact register spacing; misuse can silently create mismatched controls/routes. `ARIZONA_MAX_DAI`, `ARIZONA_MAX_ADSP`, and fixed enum sizes are ABI-like limits that dependent codec files must respect.
- Study notes: this header is the map for exported shared functionality. Read it first to understand which parts of `arizona.c` are reusable API versus internal helper.
