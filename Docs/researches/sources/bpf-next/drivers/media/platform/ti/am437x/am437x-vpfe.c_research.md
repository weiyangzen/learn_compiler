# Research: sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe.c

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/am437x/am437x-vpfe.c`
Full AM437x VPFE capture driver combining legacy CCDC register programming, async subdevice binding, format negotiation, input/std selection, cropping, VB2 DMA capture, IRQ-driven buffer rotation, and suspend/resume context save/restore. Important symbols are `vpfe_device`, `vpfe_ccdc` helpers, `vpfe_config_image_format()`, `vpfe_set_input()`, the VB2 ops, and the ISR/field-handling logic for progressive vs interlaced capture. Dependencies include one upstream V4L2 subdevice discovered through DT graph/fwnode, runtime PM, `am437x-vpfe.h`, and the CCDC register ABI in `am437x-vpfe_regs.h`. Visible risks are significant: `vpfe_async_bound()` indexes the `asd` argument as if it were an array, `vpfe_ccdc_get_pixel_format()` returns `V4L2_PIX_FMT_YUYV` even for raw Bayer mode, and raw pixel-format acceptance in `vpfe_ccdc_set_pixel_format()` appears inconsistent with the advertised Bayer formats, so format/reporting correctness deserves scrutiny first.
