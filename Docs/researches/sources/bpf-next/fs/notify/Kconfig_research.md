# Research: sources/bpf-next/fs/notify/Kconfig

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/Kconfig`
Top-level configuration entry for fsnotify. It defines `FSNOTIFY` as `def_bool n` and includes the sub-Kconfig files for `dnotify`, `inotify`, and `fanotify`. Integration role is purely build/config orchestration. Study note: subfeatures select `FSNOTIFY`, so the base symbol is normally enabled indirectly.
