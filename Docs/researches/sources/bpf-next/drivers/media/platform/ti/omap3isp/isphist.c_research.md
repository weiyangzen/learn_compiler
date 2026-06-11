# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isphist.c`
- Purpose: histogram statistics engine implementation with both DMA and PIO readout paths, plus `ispstat`-based parameter/configuration handling.
- Important symbols/config: `hist_reset_mem()`, `hist_setup_regs()`, `hist_buf_dma()`, `hist_buf_pio()`, `hist_buf_process()`, `hist_validate_params()`, `hist_set_params()`, `omap3isp_hist_init()`. `HIST_CONFIG_DMA` is hard-enabled at compile time.
- Dependencies: uses DMAengine (`dma_request_chan_by_mask`, `dmaengine_slave_config`, `dmaengine_prep_slave_single`), `ispstat`, `ispreg.h`, and histogram config definitions from `linux/omap3isp.h`.
- Integration role: captures per-frame histograms from the ISP hardware buffer into memory, preferring DMA when a slave-capable channel exists and falling back to PIO otherwise.
- Risks: comment notes DMA API cannot report transfer errors in the callback path. `hist_set_params()` writes `user_cfg->num_acc_frames = 1` when input was 0, but copies `user_cfg` into `cur_cfg` before that assignment, so the stored config may retain zero while runtime logic later uses `user_cfg`; that mismatch is worth scrutinizing. DMA path assumes buffer alignment/size and issues `CLEAR` before transfer.
- Study notes: histogram memory is explicitly cleared by reading it while `ISPHIST_CNT_CLEAR` is set. Accumulation is implemented in software with `wait_acc_frames`, skipping buffer extraction until the configured frame count elapses.
