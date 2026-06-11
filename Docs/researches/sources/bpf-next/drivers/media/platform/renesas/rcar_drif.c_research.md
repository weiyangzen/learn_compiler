# Research: sources/bpf-next/drivers/media/platform/renesas/rcar_drif.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar_drif.c`
- Purpose: V4L2 SDR capture driver for the R-Car DRIF block, modeled as one SDR device backed by one or two internally bonded receive channels and an asynchronously bound tuner subdevice.
- Important symbols: `struct rcar_drif_sdr` is the SDR aggregate; `struct rcar_drif` is an internal hardware channel; `formats[]` defines supported SDR sample layouts; `rcar_drif_start_streaming()` allocates clocks/DMA/buffers and starts cyclic DMA; `rcar_drif_dma_complete()` merges per-channel hardware buffers into a userspace VB2 buffer.
- Configuration/data: register programming sets I2S-style receive defaults in `mdr1`; endpoint property `sync-active` adjusts sync polarity. Dual-channel mode uses bonded devices via DT properties `renesas,primary-bond` and `renesas,bonding`.
- Dependencies/integration: depends on DMAEngine cyclic transfers, clocks, VB2 vmalloc, V4L2 SDR ioctls, and a tuner subdevice connected by V4L2 async notifier. Tuner ioctls are proxied directly to the subdev.
- Integration role: captures digital radio sample streams, using the DRIF block as a receive-only transport and the tuner subdevice for RF control/state.
- Risks: only I2S mode is really exercised per file comment; suspend/resume is stubbed. Dual-channel synchronization relies on the external master and paired DMA completion logic; if one channel lags, buffer completion waits for both. Overflow handling marks buffers with `VB2_BUF_STATE_ERROR` but otherwise keeps streaming.
- Study notes: follow `rcar_drif_probe()` → bond handling → `rcar_drif_sdr_probe()` → notifier completion → SDR video registration. For runtime behavior, the central path is cyclic DMA callback aggregation in `rcar_drif_dma_complete()`.
