# Research: sources/binutils-gdb/gdb/syscalls/i386-linux.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/i386-linux.xml`
Generated Linux i386 syscall metadata with both numbering and semantic `groups` tags. Important fields are `name`, `number`, and `groups` such as `descriptor`, `file`, `process`, `signal`, `network`, `ipc`, and `memory`; newer calls like `io_uring_*`, `landlock_*`, `statx`, and time64 variants are present, so the table tracks modern kernel ABI breadth. It depends on `arch/x86/entry/syscalls/syscall_32.tbl`, `gdb-syscalls.dtd`, and some source of group classification visible elsewhere in this prompt. Its integration role is broader than name lookup: the `groups` metadata can support syscall categorization in GDB UI or filtering. Risks are stale numbering when the kernel adds calls, and stale/incorrect grouping when a syscall spans multiple domains; the visible split between raw syscall names and group overlays suggests two maintenance sources must stay aligned.
