# Research: sources/bpf-next/include/trace/events/dlm.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/dlm.h`
- Purpose: extensive DLM tracepoint surface for lock/unlock operations, AST/BAST callbacks, RCOM/message send/receive, plock operations, and generic send/recv outcomes.
- Important symbols/configuration: many `show_*` macros decode lock flags/modes, DLM status-block flags, message header/version/type, and RCOM types; dynamic arrays are used for resource names and message payload tails (`m_extra`, `rc_buf`).
- Dependencies: `linux/dlm.h`, `linux/dlmconstants.h`, `uapi/linux/dlm_plock.h`, `linux/tracepoint.h`, plus direct inclusion of `fs/dlm/dlm_internal.h`.
- Integration role: this is a protocol- and state-machine-oriented tracing ABI for cluster lock management, exposing both high-level API operations and low-level wire/message content.
- Risks: highly ABI-sensitive because field layouts mirror on-wire DLM structures after endian conversion. Several events copy variable-length buffers based on message header lengths, so correctness depends on validated input sizes at call sites. `dlm_lock_end` rewrites some kernel-lock errors to zero for trace semantics.
- Study notes: the file is best read in layers: lock API traces, callback traces, RCOM traces, generic message traces, then plock/send-recv summaries.
