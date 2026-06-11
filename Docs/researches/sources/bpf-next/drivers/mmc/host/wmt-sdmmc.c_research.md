# Research: sources/bpf-next/drivers/mmc/host/wmt-sdmmc.c

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/mmc/host/wmt-sdmmc.c`
- Purpose: platform/MMIO SD/MMC host driver for WonderMedia WM8505-family controllers, using a separate descriptor-based DMA engine and devicetree discovery.
- Important symbols/configuration: register maps cover both the SD controller and its DMA engine. `struct wmt_dma_descriptor` is a 16-byte hardware descriptor. `struct wmt_mci_caps` carries SoC-specific limits from `of_match_table`, and `struct wmt_mci_priv` stores MMIO base, IRQs, DMA descriptor memory, clock, active request pointers, and completion objects.
- Request/data path: `wmt_mci_request()` sends command-only requests directly, but for data requests it maps SG entries, programs block length/count, expands the SG list into one DMA descriptor per block, configures DMA direction, starts DMA, and starts the command. Final completion is split between `wmt_mci_regular_isr()` and `wmt_mci_dma_isr()`, with `wmt_complete_data_request()` reconciling both sides.
- MMC integration: `wmt_mci_ops` exposes `.request`, `.set_ios`, `.get_ro`, and `.get_cd`. `probe()` pulls capability data from `compatible = "wm,wm8505-sdhc"`, maps registers via OF, gets two IRQs, allocates coherent descriptor memory sized as `mmc->max_blk_count * 16`, enables the SD clock, resets hardware, and registers the host.
- Dependencies/integration role: depends on platform bus, OF address/IRQ/clock helpers, DMA mapping, coherent DMA memory, and the MMC core. Card-detect and power polarity can be inverted by devicetree booleans `sdon-inverted` and `cd-inverted`.
- Risks/study notes: there is no explicit locking around `priv->req`, `priv->cmd`, `priv->comp_cmd`, and `priv->comp_dma`; correctness relies on the MMC core issuing one request at a time. Descriptor generation assumes SG data can be split cleanly into block-sized DMA descriptors until `req->data->blocks` is reached. Suspend/resume only resets/gates hardware and re-enables a small subset of state, so recovery behavior depends on the controller tolerating reinitialization.
