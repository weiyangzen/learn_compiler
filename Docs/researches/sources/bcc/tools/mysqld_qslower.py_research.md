# Research: sources/bcc/tools/mysqld_qslower.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/mysqld_qslower.py`
- Purpose: traces MySQL USDT query start/done probes and emits queries slower than a threshold.
- Important symbols/config: `start_tmp` caches timestamp and query pointer per TID; `data_t` includes PID, start timestamp, delta, and a fixed-size `query[128]`; threshold is inlined as a nanosecond constant.
- Dependencies/integration: requires a MySQL build with DTrace probes (`-DENABLE_DTRACE=1`); uses USDT probes `query__start` and `query__done`.
- Risks/study notes: query strings are truncated to 128 bytes and captured at completion from the original pointer; no CLI parser beyond positional argv, so invalid inputs fail via custom `usage()` only.
