# Research: sources/bpf-next/tools/testing/selftests/filesystems/dnotify_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/dnotify_test.c`
Purpose: minimal dnotify sample/test that registers directory notifications and prints incoming events forever.

Important symbols/configuration: installs `SIGRTMIN + 1` handler capturing `si_fd`, opens `"."`, applies `F_SETSIG` and `F_NOTIFY` with `DN_MODIFY|DN_CREATE|DN_MULTISHOT`, then loops on `pause()`.

Dependencies/integration: legacy `fcntl` dnotify interface and realtime signals. It appears more like a manual/extended test binary than an automated assertion-driven selftest.

Risks/study notes: no cleanup, no exit path, no kselftest harness, and no pass/fail automation. Useful mainly as a compact illustration of old dnotify mechanics.
