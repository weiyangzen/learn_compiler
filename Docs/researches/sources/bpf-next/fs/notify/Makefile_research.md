# Research: sources/bpf-next/fs/notify/Makefile

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/Makefile`
Build glue for fsnotify core and subdirectories. Core objects `fsnotify.o notification.o group.o mark.o fdinfo.o` are compiled when `CONFIG_FSNOTIFY` is set, while `dnotify/`, `inotify/`, and `fanotify/` are always descended into via `obj-y`. Integration note: whether those subdirs contribute objects is still gated by their own Kconfig-controlled `obj-$(CONFIG_...)` lines.
