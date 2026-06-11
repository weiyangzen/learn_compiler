# Research: sources/bpf-next/tools/testing/selftests/proc/proc-loadavg-001.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-loadavg-001.c`
- Purpose: checks that `/proc/loadavg` reports the last PID correctly inside a fresh PID namespace.
- Important symbols: `unshare(CLONE_NEWPID)`, then child reads `/proc/loadavg` and inspects the final `" 1\n"` and later `" 2\n"` suffix after creating another process.
- Dependencies/integration: relies on PID namespaces, `/proc/loadavg` formatting, and `waitpid()`. Returns `4` on `ENOSYS`/`EPERM`.
- Risks/study notes: validation is intentionally minimal and format-fragile; it only inspects the trailing PID token, not the rest of the file.
