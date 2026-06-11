# Research: sources/bcc/tools/old/gethostlatency.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/gethostlatency.py`
Purpose: user-space DNS latency tracer for `getaddrinfo`, `gethostbyname`, and `gethostbyname2`. Important symbols: `start` hash of `val_t { host, ts }`, `do_entry()` reading `ctx->di`, `do_return()` computing microsecond latency. Dependencies/integration: attaches uprobes/uretprobes to libc (`name="c"`), assuming calling conventions where the hostname is in `di`. Risks/study notes: strongly architecture/ABI-specific, fixed 80-byte host buffer, and legacy symbol set omits newer resolver APIs; good example of user-library tracing rather than kernel events.
