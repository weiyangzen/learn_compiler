# Research: sources/bpf-next/kernel/gcov/fs.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/gcov/fs.c`
Debugfs frontend for kernel gcov data: `gcov_node` models directories/data files/symlinks under `/sys/kernel/debug/gcov`, and `gcov_iterator` plus seq_file ops expose synthesized `.gcda` content in `PAGE_SIZE` chunks using `convert_to_gcda()`. Core integration points are `gcov_event()` for add/remove notifications, `gcov_fs_init()` for tree bootstrap and event replay, `gcov_persist`/`save_info()` for unloaded-module accumulation, and reset paths via file write or global `reset`. Risks are mostly lifecycle/concurrency complexity around `node_lock`, path parsing/symlink generation, and compatibility handling when multiple loaded or unloaded copies of the “same” file are merged.
