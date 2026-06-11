# Research: sources/bpf-next/sound/soc/ti/omap-mcbsp.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcbsp.c`
Primary OMAP McBSP CPU DAI driver. It owns reservation/IRQ setup, register-cache-backed configuration, DMA threshold management, clock-source selection, QoS latency tuning, FIFO-based delay reporting, and DAI format/clock/sysclk translation into McBSP register fields. Important symbols/functions are `omap_mcbsp_request/free`, `omap_mcbsp_start/stop`, `omap_mcbsp_dai_set_dai_fmt`, `omap_mcbsp_dai_hw_params`, platform-data capability variants (`omap2420_pdata` વગેરે), and sysfs knobs `max_{tx,rx}_thres` plus `dma_op_mode`. Dependencies are `omap-mcbsp-priv.h`, `omap-mcbsp.h`, runtime PM, OF/platform data, sidetone helper, and `sdma-pcm`. Risks: global static `omap_mcbsp_dai` is mutated at probe based on register size, so mixed 16-bit/32-bit instances could be surprising; request/free and active/configured flags are subtle; threshold-mode packet-size search can fail for awkward period sizes. Study notes: this driver supports both classic platform-data and DT, combined or split IRQ lines, and uses cached register images heavily during reset/start sequencing.
