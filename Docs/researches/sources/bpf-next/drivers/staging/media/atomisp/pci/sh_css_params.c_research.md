# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_params.c`
Primary host-side ISP parameter engine. It owns default tables/configs, allocates DDR/HMM-backed parameter buffers, converts/stores FPN/shading/morph/DVS/MACC and ISP memory initializers, manages stream/global/per-frame ISP configs, computes zoom/motion-derived UDS/crop state, serializes `sh_css_sp_group`/stage structs to DDR, reference-counts parameter-set blobs, and enqueues them to SP queues in `sh_css_param_update_isp_params()`. Dependencies are extensive across firmware, HMM/MMGR, kernel host interfaces for many ISP kernels, queues, GDC, MIPI, shading, DVS, and shared ABI headers; the main study path is `ia_css_stream_isp_parameters_init()` -> `sh_css_init_isp_params_from_global/config()` -> `sh_css_param_update_isp_params()` -> `sh_css_params_write_to_ddr_internal()`, and the biggest risks are ABI/layout fragility, large global mutable state, manual refcount/lifetime management, legacy branches kept alive intentionally, and error handling that sometimes reports invalid combinations (for example DPC+BDS) while still pushing updates for internal testing.
