# Research: sources/bpf-next/drivers/platform/surface/aggregator/trace.h

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/trace.h`
Declares the SSAM tracepoint surface: enums for packet/request states and target categories, helper extractors for packet/request metadata, and event classes for frames, packets, requests, allocations, pending counts, and error injection. It integrates with all transport/request code via `trace_ssam_*` calls and is critical for debugging state transitions without exposing raw kernel pointers (`ssam_trace_ptr_uid()`). Visible risk: several pretty-printer macros (`ssam_show_packet_type`, `ssam_show_packet_state`, `ssam_show_request_type`, `ssam_show_request_state`) reference `flags` instead of their formal parameter names, which looks like a compile-time macro bug unless hidden context provides `flags`.
