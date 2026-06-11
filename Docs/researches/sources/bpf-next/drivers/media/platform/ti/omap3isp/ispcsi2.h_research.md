# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsi2.h`
- Purpose: declares CSI-2 pixel-format IDs, IRQ enums, control/context/timing structs, pad/output constants, and the `isp_csi2_device` aggregate used by the driver.
- Important symbols/config: `enum isp_csi2_pix_formats`, `struct isp_csi2_ctx_cfg`, `struct isp_csi2_timing_cfg`, `struct isp_csi2_ctrl_cfg`, `CSI2_OUTPUT_CCDC`, `CSI2_OUTPUT_MEMORY`, `struct isp_csi2_device`.
- Dependencies: includes Linux scalar/video types; references `isp_csiphy`, `isp_video`, `isp_device`, media state, waitqueues, and pipeline stream state defined elsewhere.
- Integration role: header models CSI2 as a multi-context receiver with per-context ping/pong addresses and format state, even though visible code mostly drives `contexts[0]`.
- Risks: `ISP_CSI2_MAX_CTX_NUM` is 7 and the array size is `+ 1`, which is correct for 0..7 indexing but easy to mishandle. The `output` field is a bitmask while several helper paths assume constrained combinations.
- Study notes: `format_id` is the hardware CSI-2 format code written into `CTX_CTRL2`; `dpcm_decompress` is tracked both at device and context level, which matters when reading config paths.
