# Research: sources/bpf-next/include/linux/io_uring.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io_uring.h`
- Purpose: small integration header exposing io_uring task-lifecycle hooks to the rest of the kernel.
- Important symbols/config: under `CONFIG_IO_URING`, declares cancel/free/fork helpers, opcode-to-string lookup, and `io_is_uring_fops()`. Inline wrappers only call heavy helpers when `current->io_uring`, `tsk->io_uring`, or `tsk->io_uring_restrict` are set.
- Dependencies/integration/risks/study notes: depends on `task_struct` fields and file/xarray types. Integration role is process/file lifecycle cleanup in generic kernel paths. On !`CONFIG_IO_URING`, everything compiles to inert stubs, so callers must not depend on side effects when the feature is disabled.
