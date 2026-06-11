# Research: sources/bpf-next/fs/coredump.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coredump.c`
Purpose: core-dump orchestration for file, pipe, and AF_UNIX-socket backends, plus VMA snapshotting and generic dump helpers. Important symbols/config: sysctls `core_pattern`, `core_uses_pid`, `core_pipe_limit`, `core_sort_vma`, `core_file_note_size_limit`; parsing helpers (`coredump_parse`, `cn_printf`, `%` expansions); backends (`coredump_file`, `coredump_pipe`, `coredump_socket`); lifecycle (`coredump_wait`, `do_coredump`, `coredump_cleanup`); and VMA filtering/snapshot logic (`vma_dump_size`, `dump_vma_snapshot`). Dependencies span signals/thread-group handling, pidfs, usermode helpers, AF_UNIX, binfmt `core_dump()` callbacks, sysctl, and MM/VMA iteration. Integration role: central kernel coredump engine; risks/study notes include complex safety checks for suid dumps and socket paths, helper recursion prevention via `RLIMIT_CORE==1`, mixed kernel/userspace coredump negotiation over sockets, and placeholder ELF-header detection done after dropping `mmap_lock`.
