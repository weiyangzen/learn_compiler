# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session_cookie.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session_cookie.c`
Purpose: verifies per-session cookie storage via `bpf_session_cookie()` and `bpf_session_is_return()`. Three session programs on the same function write different cookie values on entry and validate them on return, storing results in separate globals. Risk focus is cookie isolation between multiple programs attached to one session target.
