# Research: sources/bpf-next/sound/soc/uniphier/aio-core.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-core.c`
Shared hardware-control library for UniPhier AIO. It provides ring-buffer math and hardware sync (`aio_rb_*`, `aiodma_rb_*`), chip-wide PLL/glue initialization (`aio_chip_set_pll`, `aio_chip_init`, `aio_iecout_set_enable`), per-substream port/interface/SRC programming, digital volume/fade control, and DMA channel enablement. Dependencies are `aio.h`, `aio-reg.h`, regmap, and the calling CPU/compress drivers. Risks: many helpers assume caller-selected `sub->swm` topology is valid; ring-buffer pointers use hardware shadow-load semantics and magic wait loops; several settings are specialized to output-only or pass-through-only flows. Study notes: this file is the real hardware programming center, while `aio-cpu.c` mainly translates ALSA DAI callbacks into these helpers.
