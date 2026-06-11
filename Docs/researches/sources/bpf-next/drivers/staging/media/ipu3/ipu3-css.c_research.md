# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.c

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.c`
Purpose: top-level CSS runtime: format negotiation, firmware/binary selection, hardware bring-up/teardown, queue/event transport with SP firmware, per-pipeline allocation, and parameter submission.

Important symbols/configuration:
- Static format table `imgu_css_formats[]` maps V4L2 pixel formats to CSS ABI frame formats, Bayer orders, alignments, and queue eligibility.
- `imgu_css_queue_init()` normalizes queue formats, computes padded width/`sizeimage`, and attaches a supported CSS format descriptor.
- Hardware lifecycle: `imgu_css_set_powerup()`, `imgu_css_set_powerdown()`, `imgu_css_hw_init()`, `imgu_css_hw_start()`, `imgu_css_hw_stop()`, `imgu_css_hw_enable_irq()`, `imgu_css_irq_ack()`.
- Pipeline lifecycle: `imgu_css_binary_preallocate()`, `imgu_css_binary_setup()`, `imgu_css_pipeline_init()`, `imgu_css_start_streaming()`, `imgu_css_stop_streaming()`.
- Queue/event transport: `imgu_css_queue_pos()`, `imgu_css_queue_data()`, `imgu_css_dequeue_data()`, `imgu_css_buf_queue()`, `imgu_css_buf_dequeue()`.
- Format/binary selection: `imgu_css_find_binary()`, `imgu_css_fmt_try()`, `imgu_css_fmt_set()`, `imgu_css_meta_fmt_set()`.
- Parameter submission: `imgu_css_set_parameters()` builds or reuses pooled parameter blobs and enqueues them to firmware queue A.

Dependencies:
- Directly depends on firmware metadata (`ipu3-css-fw.h`), parameter builders (`ipu3-css-params.h`), DMA mapping (`ipu3-dmamap.h`), shared structs/constants (`ipu3-css.h`, `ipu3.h`, `ipu3-tables.h`), and ABI layouts from those headers.
- Talks directly to MMIO registers through `readl`/`writel` and firmware DMEM/XMEM layouts.

Integration role:
- This is the central orchestrator for the IPU3 CSS subsystem in this subset. Other files mostly supply memory mapping or parameter synthesis that this file schedules and queues.

Risks:
- `imgu_css_queue_empty()` initializes `ret` to `false` and then `ret &= ...`, so it always returns `false`; likely a logic bug.
- `imgu_css_start_streaming()` partially initializes binaries/pipelines before failure cleanup; correctness depends on cleanup paths staying symmetric.
- Ring queue protocol with firmware is strict; queue full/empty cases are common failure modes and hard to debug.
- Binary selection is conservative and resolution-heavy; capability mismatches surface only as `-EINVAL`.
- Many constants (`CSS_ABI_SIZE`, preallocated aux sizes) are heuristic overprovisions that trade memory for latency avoidance.

Study notes:
- Read in this order: queue/format model, hardware startup, pipeline init, then streaming/buffer/parameter flow.
- The firmware interface is explicit: host writes ABI structs into DMA memory, then enqueues DMA addresses through SP queues.
