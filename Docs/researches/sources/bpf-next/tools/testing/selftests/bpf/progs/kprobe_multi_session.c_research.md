# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_session.c`
Purpose: tests `kprobe.session` behavior, especially entry-program return controlling whether the paired return probe runs. `session_check()` counts hits by function IP and deliberately returns `1` for test functions 5–8 so their return probes are skipped; it also includes an exact-symbol session attachment to exercise the fast symbol path. Study note: session probes behave differently from ordinary kprobes because entry return is part of control flow.
