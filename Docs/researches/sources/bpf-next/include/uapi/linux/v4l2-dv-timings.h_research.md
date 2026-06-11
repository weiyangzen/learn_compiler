# Research: sources/bpf-next/include/uapi/linux/v4l2-dv-timings.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/v4l2-dv-timings.h`
Purpose: predefined V4L2 digital-video timing initializers for CEA, DMT, CVT, and SDI modes.

- Important symbols: `V4L2_INIT_BT_TIMINGS` and the long list of `V4L2_DV_BT_*` macro initializers such as `V4L2_DV_BT_CEA_1920X1080P60`, `V4L2_DV_BT_DMT_1024X768P60`, `V4L2_DV_BT_SDI_720X487I60`.
- Dependencies: relies on many timing/flag/type macros defined elsewhere in the V4L2 DV timing UAPI (`V4L2_DV_BT_656_1120`, `V4L2_DV_FL_*`, `V4L2_DV_BT_STD_*`, polarity flags).
- Integration role: callers embed these macros to initialize `struct v4l2_dv_timings`/BT timing data without retyping pixel clocks, blanking intervals, aspect flags, and VIC identifiers.
- Risks: these are macro initializers, not functions; they depend on exact surrounding struct layout and can be fragile under type/context mismatch. The GCC compatibility branch exists specifically because anonymous-union initialization used to differ.
- Study notes: the file is effectively a catalog of canonical timings. The repeated shape makes it useful to compare what changes across standards: interlace flag, polarity, pixel clock, blanking, aspect, and VIC/HDMI VIC tags.
