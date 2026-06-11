# Research: sources/bpf-next/include/dt-bindings/sound/samsung-i2s.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/samsung-i2s.h`
Samsung I2S clock index binding header. `CLK_I2S_CDCLK`, `CLK_I2S_RCLK_SRC`, and `CLK_I2S_RCLK_PSR` identify gate/mux/divider clocks exported by the I2S block. Study note: comments map these IDs to specific register concepts (`IISMOD`, `IISPSR`), which is useful when tracing driver clock lookups.
