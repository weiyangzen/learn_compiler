# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/wakeup_source_fail.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/wakeup_source_fail.c`
- Purpose: negative tests for wakeup-source ksym API misuse: leaked read lock, field access on opaque lock, unlock without valid lock, NULL unlock, and unsafe head dereference.
- Key symbols: opaque `struct bpf_ws_lock`; ksums `bpf_wakeup_sources_read_lock`, `_unlock`, `_get_head`.
- Dependencies/integration: syscall-attached BPF programs and verifier error matching around trusted refs and opaque-pointer rules.
- Risks/study notes: documents API contract by failure mode; opaque lock objects are intentionally non-dereferenceable and must participate in balanced acquire/release.
