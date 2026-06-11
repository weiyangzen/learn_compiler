# Research: sources/bpf-next/fs/notify/inotify/Makefile

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/inotify/Makefile`
Build glue for inotify, producing `inotify_fsnotify.o` and `inotify_user.o` when `CONFIG_INOTIFY_USER` is enabled. Its role is straightforward but relevant for object ownership split: one file implements backend event handling, the other the syscall/file-descriptor frontend. No logic risk here beyond understanding the compilation boundary.
