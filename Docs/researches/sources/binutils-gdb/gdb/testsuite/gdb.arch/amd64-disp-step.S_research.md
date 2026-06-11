# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step.S`
Purpose: omnibus x86-64 displaced-stepping fixture covering several special instruction forms. Important symbols: labeled snippets for `test_call`/`test_ret`, absolute indirect jump and `rep ret`, `test_syscall`, prefixed `test_int3`, RIP-relative arithmetic into multiple destination registers (`rax`..`rdi`), and RIP-relative indirect jump `test_jmp`; `main` also calls external `setup_signal_handler`. Dependencies: companion signal setup file and libc `exit`. Integration role: gives GDB many individually addressable stepping targets inside one binary. Risks/study notes: code layout is non-linear and data is embedded in `.text`, so labels rather than normal control flow define the test surface.
