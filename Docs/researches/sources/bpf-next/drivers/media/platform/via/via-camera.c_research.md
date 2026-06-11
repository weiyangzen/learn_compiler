# Research: sources/bpf-next/drivers/media/platform/via/via-camera.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/via/via-camera.c`
Purpose: complete driver for the VIA Chrome integrated camera controller, built around a platform device, a framebuffer-backed capture engine, and an OV7670 sensor subdevice.

Important symbols/configuration: `struct via_camera` owns V4L2 device state, sensor/power GPIOs, framebuffer-resident capture buffers, formats, and vb2 queueing. Module parameters `flip_image` and `override_serial` affect sensor orientation and OLPC serial-port conflict handling. Sensor lifecycle is handled by `via_sensor_power_*()` and `viacam_configure_sensor()`. Hardware control is via MMIO helpers and register programming in `viacam_ctlr_cbufs()`, `viacam_set_scale()`, `viacam_ctlr_image()`, and engine start/stop helpers. Capture completion uses a threaded IRQ: `viacam_quick_irq()` acks/wakes, `viacam_irq()` copies from framebuffer capture buffers into queued VB2 scatter-gather memory via `viafb_dma_copy_out_sg()`. V4L2 ops cover format negotiation, buffer streaming, frame sizes/intervals, and input selection. `viacam_probe()` wires the sensor, IRQ, vb2 queue, and video device; PM hooks restart the engine across suspend/resume.

Dependencies/integration: tightly coupled to `viafb`/`via-core` infrastructure, OV7670 sensor support, GPIO descriptors, V4L2 subdev APIs, and VB2 DMA-SG. The driver uses framebuffer memory as the hardware capture backing store instead of direct VB2 DMA addresses.

Risks/study notes: the design is explicitly OLPC/VIA-specific, including GPIO names, serial-port mux conflict logic, and hard-coded VGA sensor operation with controller downscaling. The single global `via_cam_info` is a deliberate singleton hack. IRQ completion copies captured data rather than zero-copy exporting it, so performance and latency depend on framebuffer-to-SG copy cost. The probe path overwrites `ret` after `vb2_queue_init(vq)` without checking it, which is a visible robustness issue.
