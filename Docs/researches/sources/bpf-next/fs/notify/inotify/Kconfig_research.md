# Research: sources/bpf-next/fs/notify/inotify/Kconfig

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/inotify/Kconfig`
Build configuration for `CONFIG_INOTIFY_USER`, selecting `FSNOTIFY` and enabling userspace inotify syscalls and fd-based event delivery. The help text documents intended semantics and positions inotify as the successor to dnotify. Integration role is purely configurational, controlling whether the inotify frontend is compiled and registered. Study note: defaults to `y`, so much of fsnotify core must assume inotify can coexist with fanotify.
