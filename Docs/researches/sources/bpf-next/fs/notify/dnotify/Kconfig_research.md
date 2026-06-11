# Research: sources/bpf-next/fs/notify/dnotify/Kconfig

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/dnotify/Kconfig`
Defines legacy `DNOTIFY` support, default `y`, and `select FSNOTIFY`. Purpose is user-configurable enablement of the older per-fd signal-based directory notification system. Integration role is to pull in fsnotify infrastructure when dnotify is enabled. Risk/study note: the help text explicitly marks dnotify as inferior but compatibility-relevant.
