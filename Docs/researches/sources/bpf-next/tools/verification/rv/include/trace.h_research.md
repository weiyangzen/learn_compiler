# Research: sources/bpf-next/tools/verification/rv/include/trace.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/include/trace.h`
**Purpose:** trace-instance wrapper API around `tracefs`/`traceevent`. **Important symbols:** `struct trace_instance`, `trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`, `collect_registered_events()`. **Dependencies/integration:** used by in-kernel monitor runtime. **Risks/study notes:** wraps opaque library types; callers own lifecycle correctness.
