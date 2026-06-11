# Research: sources/bpf-next/sound/soc/ti/omap-dmic.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-dmic.c`
CPU DAI driver for the OMAP digital microphone controller. `struct omap_dmic` holds MMIO, clocks, QoS, DMA metadata, and active stream state; the DAI ops select input/output clocks (`set_sysclk`), compute a legal divider from `fclk_freq`/`out_freq`, map 2/4/6 channels to UP enables, program FIFO threshold and format in `prepare`, and toggle DMA/uplink bits in `trigger`. Dependencies are `omap-dmic.h` register definitions, runtime PM, DMAengine PCM, and the TI `sdma-pcm` helper. Risks: only `S32_LE` at 96/192 kHz is exposed; clock reparenting while active is blocked but depends on `active`/HW state staying consistent; `prepare` writes `CTRL` twice with nearly identical content. Study notes: `threshold` drives both DMA burst size and latency QoS calculation, and the driver assumes “legacy” channel groupings of 2/4/6.
