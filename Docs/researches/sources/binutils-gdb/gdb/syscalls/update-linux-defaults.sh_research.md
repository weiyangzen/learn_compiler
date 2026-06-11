# Research: sources/binutils-gdb/gdb/syscalls/update-linux-defaults.sh

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/update-linux-defaults.sh`
- Purpose: generates `linux-defaults.xml.in`, which appears to be a syscall-to-group metadata table derived from `strace` sources rather than kernel headers.
- Important symbols/configuration: scans `$d/src/linux/` for `T*` classification flags plus `SEN(...)`, normalizes them through `grep`/`sed`/`awk`, maps flags like `TD/TF/TI/TM/TN/TP/TS` to `descriptor/file/ipc/memory/network/process/signal`, and emits `<syscall name=... groups="..."/>`.
- Dependencies/integration/risks/study notes: tightly coupled to `strace` source layout and macro conventions; output has no syscall numbers, only default groups, so it is metadata to merge with per-arch tables rather than a standalone number source.
