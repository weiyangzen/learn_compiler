# Research: sources/bpf-next/sound/soc/samsung/smdk_wm8994pcm.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/smdk_wm8994pcm.c`
Purpose: SMDK machine driver for Samsung PCM controller plus WM8994 in PCM/DSP_B mode. Key symbols: `smdk_wm8994_pcm_hw_params()`, `smdk_wm8994_pcm_ops`, single `smdk_dai`, and `smdk_pcm` card. Dependencies/integration: drives WM8994 FLL1/sysclk and Samsung PCM `set_sysclk()`/`set_clkdiv()` using `pcm.h` IDs; fixed to 8 kHz in current code. Risks/study notes: sample-rate support is intentionally narrow (`8000` only), and CPU/codec endpoints are hardcoded by DAI names rather than DT.
