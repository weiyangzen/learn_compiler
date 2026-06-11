# Research: sources/bcc/tools/gethostlatency.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/gethostlatency.py`
- Purpose: times libc DNS-related calls (`getaddrinfo`, `gethostbyname`, `gethostbyname2`) and prints host lookup latency events.
- Important symbols/config: `val_t` caches `comm`, host string, PID, and start timestamp per TID; `data_t` sends PID, elapsed time, command, and host over perf output.
- Dependencies/integration: attaches entry/return uprobes to libc via `name="c"` for the three symbols; optional `-p` scopes attachment to a single PID.
- Risks/study notes: correlation is per-thread only, which is correct for these synchronous calls; string capture assumes first argument is a readable user pointer and truncates hostnames at 80 bytes.
