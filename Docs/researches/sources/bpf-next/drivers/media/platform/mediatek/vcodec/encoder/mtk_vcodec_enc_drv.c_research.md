# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.c`
- Purpose: platform driver for the encoder device: probe/remove, file open/release, IRQ handling, firmware load, and per-SoC capability tables.
- Important symbols/configuration: format tables for raw input and compressed capture, `mtk_vcodec_enc_irq_handler()`, `fops_vcodec_open()/release()`, `mtk_vcodec_probe()`, and SoC `mtk_vcodec_enc_pdata` instances matched via DT compatible strings.
- Dependencies: platform resources, PM runtime, MediaTek firmware helpers, mem2mem init, encoder frontend ops, IRQ registers, debugfs.
- Integration role: owns the `mtk_vcodec_enc_dev`, exposes `/dev/video*`, binds DT compatibility to supported formats/bitrate limits/core IDs, and creates the ordered encode workqueue.
- Risks: IRQ handler assumes `curr_ctx` is valid when interrupt fires. Release path explicitly `cancel_work_sync()` to avoid use-after-free; that comment signals a past lifetime bug. Chip capability selection is split across DT and firmware capability bits.
- Study notes: MT8173 exposes separate H.264 and VP8 compatibles; later chips appear H.264-only in this subset.
