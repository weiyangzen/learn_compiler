# Research: sources/bpftrace/cmake/FindLibBcc.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibBcc.cmake`
- Purpose: Finds libbcc and related runtime/static pieces, with extra checks needed for static linking.
- Important symbols/configuration: `LIBBCC_LIBRARIES`, `LIBBCC_BPF_LIBRARIES`, `LIBBCC_LOADER_LIBRARY_STATIC`, `LIBBCC_BPF_CONTAINS_RUNTIME`.
- Dependencies/integration: Required top-level dependency; interacts with `LibBpf`, `LibElf`, `LibLzma`, optionally `LibZ`.
- Risks and study notes: Static linking path manually pulls transitives; runtime capability check uses `bcc_usdt_foreach` as a proxy, not because bpftrace uses it directly.
