# Research: sources/bpf-next/tools/verification/rv/src/trace.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/src/trace.c`
**Purpose:** lifecycle and event-collection helpers for tracefs-backed RV trace instances. **Important symbols:** `create_instance()`, `destroy_instance()`, `collect_registered_events()`, `trace_instance_init()`, `trace_instance_start()`, `trace_instance_destroy()`. **Dependencies/integration:** wraps `tracefs_instance_*`, `tracefs_local_events()`, and `tep` sequencing for `in_kernel.c`. **Risks/study notes:** `trace_instance_start()` exists but visible callers mostly call `tracefs_trace_on()` directly; stop behavior relies on `should_stop()` being polled on each event pass.
