# Research: sources/bpf-next/tools/testing/selftests/ftrace/poll.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/ftrace/poll.c`
Purpose: tiny utility to poll a file for `POLLIN` or `POLLPRI`, optionally with timeout, and return status for scripts.

Important symbols/configuration: options `-I`, `-P`, `-t timeout`; for `POLLIN`, performs a draining read loop first to clear pending data; returns `1` on timeout, `0` on event, `-1` on usage/open/poll failure.

Dependencies: standard `poll(2)`, file I/O.

Integration role: script-friendly helper for ftrace trigger files or tracefs/debugfs interfaces that expose readiness via poll.

Risks: returns `-1` from `main`, which becomes shell exit status `255`; scripts must treat nonzero generically. Reset-by-read only applies to `POLLIN`, not `POLLPRI`.

Study notes: the read-drain step is the main behavior to notice when interpreting polling results in tests.
