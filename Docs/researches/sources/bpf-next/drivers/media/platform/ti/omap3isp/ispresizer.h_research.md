# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.h`
Purpose: declares the resizer’s public types, enums, and device state container.

Important symbols/configuration: `COEFF_CNT`, `struct isprsz_coef`, `struct resizer_ratio`, `struct resizer_luma_yenh`, pad indices `RESZ_PAD_SINK`/`RESZ_PAD_SOURCE`, and `struct isp_res_device`, which holds formats, crop state, DMA/video nodes, pending crop application, wait/stop synchronization, and the spinlock protecting active configuration against IRQ-time updates.

Dependencies: depends on `isp.h` types such as `struct isp_video` and `enum isp_pipeline_stream_state`, and on V4L2/media structs referenced through those headers.

Integration role: shared contract between the resizer implementation and the broader ISP driver. The `isp_res_device` layout explains why the `.c` file can bridge media entity, V4L2 subdev, and DMA queue state in one object.

Risks: the header declares `omap3isp_resizer_suspend()` and `omap3isp_resizer_resume()` but they are not defined in the visible `.c`; in this subset they are unresolved. Bitfield state like `applycrop:1` is compact but makes concurrent behavior harder to audit.

Study notes: read this before `ispresizer.c`; it defines the state machine surface and the meaning of `crop.request` versus `crop.active`.
