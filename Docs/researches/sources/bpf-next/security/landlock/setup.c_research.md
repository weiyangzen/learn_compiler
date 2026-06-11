# Research: sources/bpf-next/security/landlock/setup.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/setup.c`
Purpose: Landlock LSM bootstrap: errata computation, hook registration, blob-size declaration, and final initialization marker. Important symbols: `landlock_initialized`, `landlock_lsmid`, `landlock_blob_sizes`, `landlock_errata`, `compute_errata()`, and `landlock_init()`. Dependencies: `cred.h`, `task.h`, `fs.h`, `net.h`, `id.h`, `errata.h`, and LSM framework macros. Integration role: wires Landlock into the kernel LSM stack and exposes blob sizing to `lsm_init.c`. Risks/study notes: `compute_errata()` silently depends on the compile-time table in `errata.h`; initialization ordering matters because later code checks `landlock_initialized` to reject syscalls cleanly.
