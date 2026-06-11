# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_drv.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_drv.c`
Main platform/V4L2 driver entrypoint: probe/remove, mem2mem scheduling, control registration, media-graph exposure, and runtime job lifecycle.

- Purpose:
  - Binds DT compatibles to `hantro_variant`.
  - Builds `/dev/video*` encoder/decoder nodes plus media entities/links.
  - Owns mem2mem queue setup, control handler setup, runtime PM/clocks, and watchdog completion/error handling.
- Important symbols:
  - `hantro_get_ctrl()`, `hantro_get_ref()`: generic control/reference lookup helpers used by codec backends.
  - `hantro_job_finish[_no_pm]()`, `hantro_irq_done()`, `hantro_watchdog()`: central completion/error path.
  - `device_run()`: mem2mem scheduler callback; powers hardware, enables clocks, copies metadata, dispatches `ctx->codec_ops->run()`.
  - `controls[]`: stateless V4L2 control matrix keyed by codec bitmask.
  - `hantro_disable_multicore()`: suppresses secondary identical cores until true multicore scheduling exists.
  - `hantro_get_v4l2_m2m_dev()`: optionally shares one mem2mem device across DT-matched “shared devices”.
- Dependencies:
  - Runtime PM, bulk clocks, reset framework, media controller/V4L2 mem2mem, videobuf2 DMA-contig.
  - Variant tables and codec helpers from `hantro.h`/`hantro_hw.h`.
- Integration role:
  - This is the orchestrator. Codec-specific files only program registers and private buffers; this file manages userspace ABI and hardware lifetime.
- Risks:
  - `device_run()` leaks power/clocks on failure after `pm_runtime_resume_and_get()` or after `clk_bulk_enable()`: the shared `err_cancel_job` path calls `hantro_job_finish_no_pm()` instead of undoing PM/clock state.
  - Shared-m2m-device logic depends on probe ordering and `platform_get_drvdata()` visibility; races are partly avoided but worth tracing.
  - Multicore suppression intentionally hides hardware instances, so DT topology matters for effective device exposure.
- Study notes:
  - The control handlers for VP9/HEVC/AV1 can trigger dynamic output-format resets via `hantro_reset_raw_fmt()`, so format negotiation is partly control-driven, not only `S_FMT`-driven.
