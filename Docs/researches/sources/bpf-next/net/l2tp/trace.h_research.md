# Research: sources/bpf-next/net/l2tp/trace.h

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/l2tp/trace.h`
Defines tracepoints for L2TP tunnel/session lifecycle and sequencing, using `TRACE_EVENT`/`DECLARE_EVENT_CLASS` wrappers and symbolic printers for encapsulation and pseudowire types. Important events are `register_tunnel`, `delete_tunnel`, `register_session`, sequence-number updates/resets, and packet discard reasons; it depends on `<linux/tracepoint.h>`, `<linux/l2tp.h>`, and internal `l2tp_core.h`, and is included into the tracing build via `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE`. Integration role is observability only, but note the apparent `register_session` `TP_printk` bug printing `sid/psid` where `tid/ptid` labels are claimed.
