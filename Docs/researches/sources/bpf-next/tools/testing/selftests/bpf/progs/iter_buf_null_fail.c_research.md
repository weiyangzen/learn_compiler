# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iter_buf_null_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iter_buf_null_fail.c`
Purpose: checks verifier handling of nullable iterator buffer pointers. `ctx->key` is treated as `PTR_TO_BUF | PTR_MAYBE_NULL | MEM_RDONLY`; direct dereference must fail, while a local copy guarded by `if (!key) return 0;` succeeds. Risk focus is unsound null-elision on iterator-provided buffers.
