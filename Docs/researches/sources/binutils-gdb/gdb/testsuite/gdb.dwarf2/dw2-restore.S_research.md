# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-restore.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-restore.S`
- Purpose: exercises `.cfi_remember_state` / `.cfi_restore_state` handling during unwinding through divergent control flow.
- Important symbols/configuration: `_start` calls `foo`; `foo` saves frame state, jumps into a crashing path at label `2`, then uses restored CFI state to model the return path at label `1`; null store `movq $0,(%rax)` crashes intentionally.
- Dependencies/integration: relies on assembler CFI directives rather than explicit `.debug_frame` bytes; useful for GDB unwinder behavior at the crash site.
- Risks/study notes: no libc and no normal exit path beyond `_start`; the testcase is about CFI state-machine correctness, not program logic.
