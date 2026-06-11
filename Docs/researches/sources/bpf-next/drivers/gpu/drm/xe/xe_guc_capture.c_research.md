# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture.c`
- Implements GuC error-state capture end to end: static register descriptor tables, ADS capture-list generation, runtime parsing of GuC log capture output, manual capture, matching captured nodes to exec queues, and formatted snapshot printing.
- Important symbols are the per-platform descriptor tables (`xe_lp_lists`, `xe_hpg_lists`, `xe3p_lists`), steered-register extension flow (`xe_guc_capture_steered_list_init()`), list/cache builders (`xe_guc_capture_getlist*()`), and runtime/output structures around `__guc_capture_parsed_output`.
- Integration role spans ADS population, GuC log processing, devcoredump, and engine snapshot reporting. Main risks are complex ring-buffer parsing, partial/multi-node capture stitching, dependency on topology-derived DSS steering, and a noted FIXME where print paths still dereference live GT pointers instead of pure snapshot data.
