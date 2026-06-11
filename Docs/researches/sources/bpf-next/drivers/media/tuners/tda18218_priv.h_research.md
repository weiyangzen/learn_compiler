# Research: sources/bpf-next/drivers/media/tuners/tda18218_priv.h

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda18218_priv.h`
Purpose: private register map and state for TDA18218. Important symbols: exhaustive `Rxx_*` register constants, `TDA18218_NUM_REGS`, and `struct tda18218_priv` holding config pointer, adapter, IF cache, and full shadow register array. Dependencies/integration: used only by `tda18218.c`. Risks: register names are the only documentation in-tree here; any off-by-one in the cached array or magic defaults can silently corrupt tuning. Study notes: read this beside `tda18218_set_params()` to decode which blocks are IF, PLL, AGC, and power-down related.
