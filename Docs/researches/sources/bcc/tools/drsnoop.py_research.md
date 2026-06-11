# Research: sources/bcc/tools/drsnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/drsnoop.py`
Purpose: trace direct reclaim latency with reclaimed page count, optional PID/TID/UID/name filters, and optional captured VM free-page state.
Important symbols/config: start/end vmscan tracepoints use `start` map keyed by `pid_tgid`; beginning snapshot stores `vm_stat[]` copied from resolved `vm_stat`/`vm_zone_stat` kernel symbol; verbose display prints `NR_FREE_PAGES` converted to KB.
Dependencies/integration: requires `/proc/kallsyms` symbol lookup and `CONFIG_KALLSYMS_ALL`; uses `ArgString` for substring filtering in user space.
Risks/study notes: `vm_stat` symbol choice is kernel-version-sensitive and copied wholesale, increasing event size; filter by name happens only after receiving events; only begin/end pairs on same thread are correlated.
