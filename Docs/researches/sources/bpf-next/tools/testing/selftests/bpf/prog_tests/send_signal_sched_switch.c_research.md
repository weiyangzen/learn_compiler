# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal_sched_switch.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/send_signal_sched_switch.c`
- Purpose: stress-style sched-switch signal test that creates many threads to generate events and exercises the send-signal program under event loss.
- Key symbols/config: `THREAD_COUNT=100`; `worker()` loops on `usleep(1)`; `serial_test_send_signal_sched_switch()` installs a trivial `SIGUSR1` handler, loads/attaches `test_send_signal_kern`, sets `pid`/`sig`, spawns workers, joins them, and destroys the skeleton.
- Dependencies/integration: same skeleton as `send_signal.c`, pthread churn to create sched-switch activity.
- Risks/study notes: explicitly marked as causing event loss; more of a stress smoke test than a deterministic assertion-heavy regression.
