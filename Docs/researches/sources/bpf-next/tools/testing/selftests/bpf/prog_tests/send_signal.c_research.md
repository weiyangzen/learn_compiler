# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal.c`
- Purpose: validates `bpf_send_signal`/`bpf_send_signal_thread` behavior from both tracepoint and perf-event contexts, including local vs remote signaling.
- Key symbols/config: `test_send_signal_common()` forks a child, synchronizes over pipes, optionally raises process priority, attaches either the tracepoint skeleton or `send_signal_perf` to a perf event, then configures BSS fields `signal_thread`, `sig`, `pid`, `target_pid`. Wrapper subtests cover tracepoint/perf/NMI, thread vs process, and remote vs local.
- Dependencies/integration: `test_send_signal_kern.skel.h`, perf_event APIs, signal handlers with/without siginfo, `read_with_timeout()` from `io_helpers.h`.
- Risks/study notes: highly timing-sensitive and environment-sensitive; NMI case may skip when hardware perf is unavailable. Good file for understanding differences between signaling current vs remote tasks.
