# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.c`
Implements the metadata-output params node that feeds ISP configuration blobs, along with default parameter programming, per-module register configuration into the load table, queue/state handling, and a simple V4L2 meta interface exposing `V4L2_META_FMT_SUN6I_ISP_PARAMS`. Key points are `sun6i_isp_params_config_default`, module-specific writers like Bayer/BDNF, and the rule that queued params become active on a later frame boundary via the shared state machine. Risks are partial-module support, dependence on userspace-provided struct layout from `uapi/sun6i-isp-config.h`, and no deep validation of config contents before writing hardware-facing tables.
