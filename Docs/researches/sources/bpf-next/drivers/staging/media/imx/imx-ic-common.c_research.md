# Research: sources/bpf-next/drivers/staging/media/imx/imx-ic-common.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-ic-common.c`
Registration glue for IPU Image Converter subdevices: it maps group IDs to task implementations (`PRP`, `PRPENC`, `PRPVF`), allocates `struct imx_ic_priv`, initializes the `v4l2_subdev`, calls the per-task `init/remove`, and registers/unregisters with the media graph. Dependencies are `imx-media.h`, `imx-ic.h`, V4L2 subdev APIs, and task-specific ops tables; integration role is the central constructor/destructor for IC tasks. Risk/study note: only the listed group IDs are supported, so adding tasks means extending the static `ic_ops` mapping and task-ID translation.
