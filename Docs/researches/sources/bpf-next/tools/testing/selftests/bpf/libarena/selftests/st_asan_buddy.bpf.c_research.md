# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_asan_buddy.bpf.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_asan_buddy.bpf.c`
Contains BPF selftests validating buddy allocator ASAN behavior for out-of-bounds and use-after-free cases. Key symbols are `asan_test_buddy_oob_single()`, `asan_test_buddy_uaf_single()`, `asan_test_buddy_blob_single()`, and syscall entrypoints decorated with `__stderr(...)` expectations for test harness matching. It depends on `buddy`, libarena allocator APIs, and helpers from `st_asan_common.h`. Risks are verifier pressure from complex checks, special-casing unpoisoned freed headers, and reliance on emitted stderr call stacks matching regex expectations.
