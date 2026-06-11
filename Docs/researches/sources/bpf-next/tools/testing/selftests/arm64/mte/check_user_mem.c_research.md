# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_user_mem.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_user_mem.c`
- Purpose/role: exercises kernel access to tagged user buffers through `read`, `write`, `readv`, and `writev`, comparing sync vs async MTE behavior when part of a buffer is retagged incompatibly.
- Key symbols/deps/risks: `check_usermem_access_fault()` is the main scenario driver; it maps/tag-modifies a 2-page buffer and iterates offsets and sizes. Visible risks: `tag_offsets[]` is initialized before `page_sz = getpagesize()`, so one configured offset starts as zero, and sync-mode success uses `syscall_len < len` instead of `< size`, which looks easy to misread or misuse.
