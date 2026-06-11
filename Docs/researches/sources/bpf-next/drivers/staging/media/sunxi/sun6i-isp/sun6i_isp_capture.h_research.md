# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.h

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.h`
Declares capture format/state structs, dimension/format helpers, state-update hooks, and setup/cleanup. Important symbols are capture dimension limits and `sun6i_isp_capture_state` with `pending/current/complete` pointers. Study note: the `#undef current` hints at name collision avoidance with kernel macros.
