# Research: sources/bcc/tools/old/stackcount.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/stackcount.py`
Purpose: counts kernel function invocations grouped by call stack for functions matching a glob/regex pattern. Important symbols: `pattern` normalization, `key_t { ip, ret[] }`, manual `get_frame()`, `trace_count()`, and `print_frame()`. Dependencies/integration: attaches a regex kprobe set via `event_re=pattern` and aggregates in a hash map. Risks/study notes: x86_64-only manual unwinding, fixed depth 10, and PID filtering is injected as inline BPF source; a useful ancestor of richer stack tools.
