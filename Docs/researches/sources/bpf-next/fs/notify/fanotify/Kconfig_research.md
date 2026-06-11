# Research: sources/bpf-next/fs/notify/fanotify/Kconfig

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/fanotify/Kconfig`
Defines `FANOTIFY` and optional `FANOTIFY_ACCESS_PERMISSIONS`. `FANOTIFY` selects `FSNOTIFY` and `EXPORTFS`; the permissions option depends on `FANOTIFY`. Integration role is enabling the filesystem-wide notification subsystem and optional permission-response mode. Study note: the permission feature is explicitly for userspace policy/scan workflows and is off by default.
