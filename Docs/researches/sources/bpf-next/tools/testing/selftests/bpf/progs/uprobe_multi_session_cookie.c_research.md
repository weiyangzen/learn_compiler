# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_cookie.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_session_cookie.c`
Purpose: validates per-session cookie storage across entry/return of single-function session uprobes. Important symbols: `check_cookie()`, `bpf_session_cookie(ctx)`, and result globals per function. Dependencies/integration: each entry stores a function-specific value into the session cookie; return side checks it. Risks/study: failure mode is cross-session contamination or incorrect return-session association.
