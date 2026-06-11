# Research: sources/bpf-next/include/uapi/linux/blktrace_api.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/blktrace_api.h`
Purpose: Public API for block-layer tracing: event categories/actions, trace record layouts, setup payloads, and trace-state constants.

Important symbols/configuration: Category enum `blktrace_cat`, action enum `blktrace_act`, notify enum `blktrace_notify`, composed action macros `BLK_TA_*`/`BLK_TN_*`, trace magic/version constants, record structs `blk_io_trace`, `blk_io_trace2`, remap payload `blk_io_trace_remap`, state constants, and user setup structs `blk_user_trace_setup`/`setup2`.

Dependencies/integration: Includes `<linux/types.h>`. This header bridges kernel trace producers and user-space trace consumers/parsers, with `blk_io_trace2` extending `action` to `__u64` and enlarging device-name capacity in setup2.

Risks: Versioned binary formats (`BLK_IO_TRACE_VERSION` vs `BLK_IO_TRACE2_VERSION`) require consumers to branch on header version. The mixed use of 16-bit and 64-bit action masks across setup structs is a compatibility hazard. Comments indicate cgroup IDs may be stored in trailing space, so parsers must not assume padding is meaningless.

Study notes: Focus on the split between category bits, low-level action IDs, and composed full action codes. `BLK_TC_SHIFT` and `BLK_TC_ACT()` are the glue.
