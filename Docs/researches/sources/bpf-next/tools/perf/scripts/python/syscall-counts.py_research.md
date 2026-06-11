# Research: sources/bpf-next/tools/perf/scripts/python/syscall-counts.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/syscall-counts.py`
- Purpose: simpler system-wide syscall counter, optionally filtered by command name.
- Important symbols/config: `for_comm` controls filtering; `syscalls = autodict()` counts by syscall ID.
- Dependencies/integration: same perf syscall enter callback pattern as the PID-aware variant.
- Risks/study notes: minimal script with the same `TypeError`-for-initialization pattern; useful as the smaller baseline before reading `syscall-counts-by-pid.py` or `sctop.py`.
