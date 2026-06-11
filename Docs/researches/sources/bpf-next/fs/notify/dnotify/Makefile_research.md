# Research: sources/bpf-next/fs/notify/dnotify/Makefile

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/dnotify/Makefile`
Minimal build rule: compile `dnotify.o` when `CONFIG_DNOTIFY` is enabled. Integration is straightforward and depends on the parent `fs/notify/Makefile` descending into the directory.
