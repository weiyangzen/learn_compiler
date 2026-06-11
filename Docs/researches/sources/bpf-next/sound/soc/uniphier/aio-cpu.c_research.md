# Research: sources/bpf-next/sound/soc/uniphier/aio-cpu.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-cpu.c`
UniPhier AIO CPU DAI/component driver and probe path. It matches DAI names/directions to hardware specs via `find_spec()`, exposes DAI ops for sysclk/pll/fmt/startup/hw_params/prepare, initializes default PLLs in LD11/PXs2 probe variants, restores active DAIs across suspend/resume, and provides mixer controls for per-output digital volume by mapping control `private_value` to hardware output ports. Dependencies are `aio.h`, regmap/syscon, clocks, reset control, OF match data containing chip specs/DAI arrays, and the common helper module. Risks: correctness depends on chip-spec tables not shown here; `find_divider()` only supports ratios encoded in fixed `mul[]/div[]`; suspend/resume manually reference-counts active AIOs with `num_wup_aios`. Study notes: `set_sysclk(AUD_CLK_A/F)` can auto-pick a usable PLL/divider combination, and probe registers one shared component with multiple DAIs plus a separate DMA platform via `uniphier_aiodma_soc_register_platform()`.
