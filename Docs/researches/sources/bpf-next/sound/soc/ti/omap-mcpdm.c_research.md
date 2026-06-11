# Research: sources/bpf-next/sound/soc/ti/omap-mcpdm.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcpdm.c`
CPU DAI driver for OMAP McPDM, handling downlink/up-link channel masks, FIFO thresholds, offset-cancel configuration, restart-on-reconfiguration, runtime PM, and QoS latency. `struct omap_mcpdm` stores per-direction `mcpdm_link_config`, `dn_rx_offset`, restart flag, IRQ/DMA metadata, and PM bookkeeping; `hw_params` translates channel counts into bitmasks and DMA burst sizes, `prepare` starts or restarts the engine as needed, and suspend/resume preserve active runtime-PM references. Dependencies are `omap-mcpdm.h`, DMAengine PCM, `sdma-pcm`, and machine-driver helper `omap_mcpdm_configure_dn_offsets()`. Risks: playback/capture assume default peer link masks when the other stream is absent; channel-count support is asymmetric (1-5 playback, 1-3 capture); restart behavior depends on correct `link_mask` change detection. Study notes: unlike McBSP, this driver auto-opens streams on first active DAI and reuses shared hardware for both directions.
