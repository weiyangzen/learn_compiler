# Research: sources/bcc/tools/ext4dist.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/ext4dist.py`
Purpose: ext4 operation latency histogram for read/write/open/fsync, with us/ms scaling and PID filtering.
Important symbols/config: same `start`/`dist` pattern as `btrfsdist`; runtime chooses between direct `ext4_file_read_iter` tracing and generic-read plus `ext4_file_operations` address filter injected from `/proc/kallsyms`.
Dependencies/integration: attaches ext4-specific probes for write/open/fsync and dynamic read probe selection based on kernel symbol availability.
Risks/study notes: read-path compatibility logic is kernel-version-driven and specific to ext4’s historical implementation; histogram only captures traced function duration, not broader request lifecycle.
