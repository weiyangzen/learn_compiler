# Research: sources/bpf-next/include/uapi/linux/omap3isp.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/omap3isp.h`
Purpose: large V4L2 userspace ABI for the TI OMAP3 image signal processor, covering private ioctls, private event IDs, statistics buffers, and configuration structs for AE/AWB, AF, histogram, CCDC, and preview blocks. Important symbols include the `VIDIOC_OMAP3ISP_*` ioctl family, `V4L2_EVENT_OMAP3ISP_*`, `omap3isp_stat_data` plus the compat-only `omap3isp_stat_data_time32`, and many pointer-heavy config structs that begin with common `buf_size`/`config_counter` fields to mirror kernel generic-stat expectations. Risks/study: this is a brittle binary ABI with `__user` pointers embedded inside nested structs, numerous range constants that userspace must honor, and explicit 32-bit time compatibility handling that matters for mixed-arch tooling.
