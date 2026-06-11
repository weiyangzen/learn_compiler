# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/io.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/io.c`
- Purpose: retrying wrappers around `write(2)` and `read(2)` that convert short I/O and transient errors into complete transfers or test failures.
- Key symbols: `test_write()` and `test_read()`.
- Dependencies/integration: used by other library code such as `elf.c` to avoid repetitive EINTR/EAGAIN handling.
- Risks/study notes: both wrappers assume the caller expects an exact byte count and treat early EOF as fatal. The `count >= 0` assertions are stylistic since `count` is `size_t`.
