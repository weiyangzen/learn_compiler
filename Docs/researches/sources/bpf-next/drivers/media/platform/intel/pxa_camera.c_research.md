# Research: sources/bpf-next/drivers/media/platform/intel/pxa_camera.c

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/intel/pxa_camera.c`
- Purpose: full V4L2 capture-host driver for the PXA27x Quick Capture Interface, including register programming, async sensor binding, DMA-engine based frame capture, and vb2 queue handling.
- Important symbols/configuration: large register/mask block for `CICR*`, `CISR`, `CIFR`, `CITOR`; media-bus translation tables `mbus_fmt[]`; core state in `struct pxa_camera_dev` and per-buffer DMA state in `struct pxa_buffer`; notifier callbacks `pxa_camera_sensor_bound/unbind`; streaming path through `pxa_camera_start_capture`, `pxa_camera_dma_irq`, and vb2 ops.
- Dependencies: V4L2 async/subdev APIs, `vb2_dma_sg`, generic DMAEngine, `sg_split`, platform data or DT endpoint parsing, sensor subdev `set_fmt/get_mbus_config/s_power` ops, and SoC clock/IRQ/MMIO resources.
- Integration role: bridges a parallel camera sensor to a `/dev/video*` capture node, translating sensor media-bus formats into host memory layouts and programming CICR timing/polarity accordingly.
- Risks: `pxa_camera_wakeup()` ignores its `state` argument and always calls `vb2_buffer_done(..., VB2_BUF_STATE_DONE)`, so error paths like `stop_streaming` appear to report successful buffers. The driver also re-links DMA live and relies on tight race handling (`pxa_camera_check_link_miss`), so ordering bugs are high impact.
- Study notes: format support is partly generic pass-through and partly host-special (`YUV422P`). The EOF interrupt only arms DMA after whole-frame boundaries, which is central to understanding why capture starts in bottom-half work rather than immediately at streamon.
