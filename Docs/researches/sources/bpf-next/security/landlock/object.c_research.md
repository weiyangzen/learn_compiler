# Research: sources/bpf-next/security/landlock/object.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/object.c`
Purpose: generic reference-counted wrapper around kernel objects used as Landlock rule keys. Important symbols: `landlock_create_object()` and `landlock_put_object()`. Dependencies: `object.h` and kernel refcount/RCU/spinlock helpers. Integration role: abstracts lifetime management for inode-backed rule keys so rules can outlive transient users and safely coordinate with RCU lookups. Risks/study notes: `underops->release()` may sleep; callers must respect ownership rules and the lock/refcount protocol around zero-to-free transitions.
