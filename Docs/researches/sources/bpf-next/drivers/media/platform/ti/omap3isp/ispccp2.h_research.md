# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.h`
- Purpose: public/internal header for the CCP2 block, defining pad indices, link-endpoint enums, per-mode config structs, and the `isp_ccp2_device` state container.
- Important symbols/config: `CCP2_PAD_SINK`, `CCP2_PAD_SOURCE`, `enum ccp2_input_entity`, `enum ccp2_output_entity`, `struct isp_interface_lcx_config`, `struct isp_interface_mem_config`, `struct isp_ccp2_device`.
- Dependencies: pulls in `linux/videodev2.h`; embeds `v4l2_subdev`, `v4l2_mbus_framefmt`, `media_pad`, `isp_video`, `regulator`, `isp_csiphy`, waitqueue/atomic state, and `enum isp_pipeline_stream_state` from other headers not shown here.
- Integration role: this is the shared ABI between CCP2 implementation and the wider OMAP3 ISP driver; it centralizes runtime state needed by streaming, registration, ISR, and format negotiation.
- Risks: `CCP2_OUTPUT_MEMORY` exists in the enum but the visible implementation comments say memory write is unsupported; that can mislead future readers. Header does not document ownership/lifetime of `phy` or `vdds_csib`.
- Study notes: `if_cfg` and `mem_cfg` mirror the two operating modes visible in `ispccp2.c`, which helps map higher-level stream state to specific hardware programming paths.
