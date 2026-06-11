# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-thread-pointer.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-thread-pointer.h`
- Purpose: architecture selector for thread-pointer access helper headers.
- Important symbols: conditional includes for x86, PPC, OR1K, else generic builtin version.
- Dependencies/integration: included by `rseq.h`; `rseq.c` and inline asm wrappers depend on `rseq_thread_pointer()`.
- Risks: architecture coverage is selective; unsupported arches fall back to builtin TP support.
- Study notes: small dispatch header, but it explains why only some arches need custom TP extraction.
