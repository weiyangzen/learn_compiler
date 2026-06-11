# Research: sources/bpf-next/tools/perf/tests/dwarf-unwind.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/dwarf-unwind.c`
- Purpose: checks DWARF user-stack unwinding against a known call chain ending in `bsearch()` from a shared library.
- Important symbols/config: `MAX_STACK`, `unwind_entry()` expected-frame table, `NO_TAIL_CALL_ATTRIBUTE`/barrier to preserve frames, and `test_dwarf_unwind__krava_*()` to build a stable stack.
- Dependencies/integration: uses `test__arch_unwind_sample()`, `unwind__get_entries()`, live `machine`/`thread` setup, and global `callchain_param`.
- Risks/study notes: correctness depends on compiler optimizations, symbol availability, unwind support, and callchain order; the test explicitly runs both caller and callee ordering modes.
