# Research: sources/bpf-next/fs/pstore/internal.h

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/internal.h`
- Purpose: internal interface contract shared across pstore core, filesystems, and optional frontends/backends.
- Important symbols: feature-gated declarations for ftrace/pmsg registration, global `psinfo`, `kmsg_bytes`, and helpers like `pstore_get_backend_records()`, `pstore_record_init()`, `pstore_mkfile()`.
- Dependencies/config: compile-time behavior changes with `CONFIG_PSTORE_FTRACE` and `CONFIG_PSTORE_PMSG`, providing no-op inline stubs when disabled.
- Integration role: centralizes cross-file linkage so `platform.c`, `inode.c`, `ftrace.c`, `pmsg.c`, and backends can stay loosely coupled.
- Risks: global `psinfo` makes much of pstore single-backend-at-a-time by design; callers must respect the feature stubs.
- Study notes: this header is the quickest way to see the internal module boundaries in the pstore subsystem.
