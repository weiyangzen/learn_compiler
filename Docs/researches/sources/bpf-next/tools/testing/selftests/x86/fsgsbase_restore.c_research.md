# Research: sources/bpf-next/tools/testing/selftests/x86/fsgsbase_restore.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/fsgsbase_restore.c`
- Purpose: ensures `PTRACE_GETREGS`/`PTRACE_SETREGS` can round-trip segment state correctly even when redirected tracee code mutates the segment register.
- Important symbols/config: `EXPECTED_VALUE`; `SEG` macro selects `%gs` on x86_64 or `%fs` on i386; `tracee_zap_segment()` intentionally swaps in `SS` selector before stopping again.
- Dependencies: `clang_helpers_32.S`/`clang_helpers_64.S` for `dereference_seg_base`, ptrace, optional `modify_ldt` or `set_thread_area`.
- Integration role: simulates debugger behavior such as GDB’s “call function in inferior” and verifies segment restoration afterward.
- Risks: test coverage degrades to no-op if a usable segment cannot be created; assumes tracer/tracee stop ordering via `SIGSTOP`; only one redirected helper path is exercised.
- Study notes: key regression target is restoring hidden segment-base state, not just visible selector values.
