# Research: sources/bpf-next/security/landlock/errata.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/errata.h`
Purpose: builds the kernel-side errata table exposed to userspace via the Landlock syscall API. Important symbols: `struct landlock_erratum`, `LANDLOCK_ERRATUM(NUMBER)`, and `landlock_errata_init[]` populated through `__has_include`-guarded ABI-specific headers. Dependencies: local `errata/abi-*.h` files and `setup.c`’s `compute_errata()`. Integration role: decouples user-visible fix markers from general ABI versioning, enabling per-ABI fix discovery. Risks/study notes: backport workflow is encoded in comments; missing `__has_include` support degrades to a boot warning and zero computed errata.
