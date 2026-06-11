# Research: sources/bpf-next/fs/lockd/procfs.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/procfs.h`
- Purpose: conditional declaration wrapper for lockd procfs support.
- Important symbols: real prototypes when `CONFIG_PROC_FS` is enabled; no-op inline fallbacks otherwise.
- Dependencies/configuration: compile-time gated by `IS_ENABLED(CONFIG_PROC_FS)`.
- Integration role: lets common initialization code call procfs setup/teardown unconditionally.
- Risks: none beyond the usual config-dependent feature presence.
- Study notes: standard kernel pattern for optional subsystems.
