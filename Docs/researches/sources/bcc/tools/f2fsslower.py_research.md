# Research: sources/bcc/tools/f2fsslower.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/f2fsslower.py`
Purpose: slow-event tracer for f2fs file operations, structurally parallel to `ext4slower` but with optional ring buffer transport.
Important symbols/config: compile-time substitutions fill `F2FS_FILE_OPERATIONS`, `FILTER_PID`, `FILTER_US`, and either `BPF_RINGBUF_OUTPUT` or `BPF_PERF_OUTPUT`; cleanup path deletes `entryinfo` after emission/filter.
Dependencies/integration: dynamic selection of `f2fs_file_read_iter` vs `generic_file_read_iter`; ring-buffer support is detected via `kernel_struct_has_field(bpf_ringbuf, waitq)`.
Risks/study notes: transport mode changes user-space polling API; `PERF_MODE` is controlled in Python, not BPF, so deployment behavior varies with kernel features; like siblings, only basename and single-thread-local outstanding op are captured.
