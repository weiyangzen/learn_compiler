# Research: sources/bcc/tools/ext4slower.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/ext4slower.py`
Purpose: slow-event tracer for ext4 reads/writes/opens/fsyncs, printing one line per operation above a threshold.
Important symbols/config: `entryinfo` stores `file*`, offset, and timestamp; `FILTER_US` and `FILTER_PID` are injected; output event includes op type, return size, offset, latency, task, and basename.
Dependencies/integration: resolves `ext4_file_operations` from kallsyms and selects `ext4_file_read_iter` vs `generic_file_read_iter` based on symbol presence.
Risks/study notes: same basename-only output and per-thread overwrite caveats as other slower tools; open/fsync “size” uses return code field; kernel symbol dependency makes unprivileged or stripped environments fail early.
