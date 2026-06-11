# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.h`
Purpose: declares the generic statistics engine API, per-buffer metadata, callback ops, and engine state structure.

Important symbols/configuration: `STAT_MAX_BUFS`, event queue depth `STAT_NEVENTS`, buffer state constants, `struct ispstat_buffer`, `struct ispstat_ops`, `enum ispstat_state_t`, and `struct ispstat`. `ispstat_generic_config` standardizes the leading fields expected across userspace config structs.

Dependencies: Linux `omap3isp.h` UAPI types, V4L2 event types, and internal ISP/video headers.

Integration role: defines the plug-in contract used by concrete stat modules. The `ops` table makes this file the abstraction boundary between reusable control/buffer code and per-engine register programming.

Risks: `priv` and `recover_priv` are untyped `void *`, so correctness depends on each engine pairing the right config struct with the right callbacks. `buf_err`/`state` interactions are subtle and must match the `.c` logic exactly.

Study notes: the buffer struct plus `ops` callbacks are the key pieces; the rest of the `.c` file is largely a state machine around them.
