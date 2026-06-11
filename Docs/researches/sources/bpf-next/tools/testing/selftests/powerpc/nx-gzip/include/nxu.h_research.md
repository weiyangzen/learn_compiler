# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nxu.h

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nxu.h`
Core NX gzip hardware ABI and helper macro header: defines DDE/CRB/CPB/CSB layouts, endian-safe `get*/put*` field accessors, completion-code enums, gzip function codes, and prototypes for `nxu_submit_job()`/`nxu_touch_pages()`. This is the most important binary-tooling surface in the NX subset; risks are endian/alignment mistakes and semantic misuse of resume-related fields like `histlen`, `subc`, `sfbt`, and DHT buffers.
