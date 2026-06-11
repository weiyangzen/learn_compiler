# Research: sources/bpf-next/fs/proc/thread_self.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/thread_self.c`
- Purpose: creates `/proc/thread-self` as a symlink to `<tgid>/task/<pid>` in the active pid namespace.
- Important symbols/config: `proc_thread_self_get_link()`, `proc_setup_thread_self()`, `proc_thread_self_init()`, `thread_self_inum`.
- Dependencies/integration: mirrors `self.c` but includes both TGID and TID. Uses delayed free of formatted path buffer.
- Risks/study notes: buffer sizing is explicit (`10 + 6 + 10 + 1`) for decimal IDs plus `/task/`; same RCU-aware allocation pattern as `/proc/self`.
