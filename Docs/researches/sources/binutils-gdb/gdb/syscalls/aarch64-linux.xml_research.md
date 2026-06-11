# Research: sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml`
- Purpose: generated AArch64 Linux syscall catalog for GDB, mapping syscall names to numbers and tagging many with semantic `groups` such as `descriptor`, `file`, `memory`, `network`, `signal`, `process`, and `ipc`.
- Important data: root is `<syscalls_info>` under `gdb-syscalls.dtd`; numbering starts at `io_setup=0` and extends through recent syscalls like `mseal=462` and xattr-at variants `463-466`. Large numeric gaps are preserved, so this is a sparse ABI table, not a dense index.
- Dependencies/integration: comments say it was generated from Linux `<sys/syscall.h>`. The `groups` attributes are not kernel-originated here; they are added during GDB’s XML generation pipeline and are likely used for syscall classification/filtering in debugger features.
- Risks/study notes: generated metadata can drift from current kernel ABIs if regeneration lags. Ungrouped entries indicate incomplete classification, not necessarily low importance. Study together with the `.xml.in` source to distinguish kernel-derived numbers from GDB-added grouping annotations.
