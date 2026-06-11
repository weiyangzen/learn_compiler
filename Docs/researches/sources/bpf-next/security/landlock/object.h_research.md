# Research: sources/bpf-next/security/landlock/object.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/object.h`
Purpose: declares the generic Landlock object container and underlying-release callback contract. Important symbols: `struct landlock_object_underops`, `struct landlock_object`, `landlock_create_object()`, `landlock_put_object()`, and `landlock_get_object()`. Dependencies: kernel refcount/spinlock/compiler headers. Integration role: shared infrastructure for ruleset keying, currently with inode-specific release behavior supplied from `fs.c`. Risks/study notes: lock ordering comment matters because inode locking nests inside object lock during teardown/races.
