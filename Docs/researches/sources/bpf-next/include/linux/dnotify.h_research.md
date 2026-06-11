# Research: sources/bpf-next/include/linux/dnotify.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dnotify.h`
Legacy directory notification header defining per-file-owner watch state and the two exported operations `dnotify_flush()` and `fcntl_dirnotify()`. `DNOTIFY_ALL_EVENTS` aggregates the old FS event mask set when `CONFIG_DNOTIFY` is enabled. Dependencies are limited to VFS file types; integration role is backward-compatible support for `F_NOTIFY` style directory monitoring. Risk/study note: when disabled it degenerates to stubs returning `-EINVAL`, and the interface is older than inotify/fanotify so code using it is compatibility-oriented.
