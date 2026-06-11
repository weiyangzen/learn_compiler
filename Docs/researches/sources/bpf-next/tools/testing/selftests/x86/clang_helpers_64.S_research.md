# Research: sources/bpf-next/tools/testing/selftests/x86/clang_helpers_64.S

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/clang_helpers_64.S`
- Purpose: 64-bit helper assembly for segment-base dereference and a page-aligned syscall test stub.
- Important symbols/config: `dereference_seg_base` reads `%gs:(0)`; `test_page` is a 4 KiB page mostly filled with `0xcc`; `test_syscall_insn` is a single `syscall` placed at the end; assembler asserts exact page length.
- Dependencies: linked into `fsgsbase_restore` and `sysret_rip`-style tests.
- Integration role: enables tests that need precisely placed instructions or unsupported inline-asm constructs.
- Risks/study notes: layout is intentionally brittle; page-size/alignment assumptions are part of the tested ABI.
