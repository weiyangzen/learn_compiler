# Research: sources/bpf-next/tools/perf/util/thread.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread.c`
Owns lifecycle and mutable state for `struct thread`: map sharing/cloning, comm history, namespace history, ELF machine detection, fork inheritance, memory reads via mapped DSOs, and cleanup of LBR stitch state. Important routines are `thread__new/delete/get/put`, `thread__init_maps`, comm/namespaces setters, `thread__fork`, `thread__e_machine`, and `thread__memcpy`. Dependencies include maps/machine/session, unwind setup, procfs, namespaces, comm lists, and RC/refcount wrappers; this file is a core glue layer between event processing and address/symbol resolution. Risks center on lifetime/locking correctness, mixed live/offline fallback logic, and the cached `e_machine`/`e_flags` path, which influences unwind and stack code.
