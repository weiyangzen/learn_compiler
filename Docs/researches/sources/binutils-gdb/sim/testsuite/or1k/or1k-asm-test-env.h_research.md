# Research: sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test-env.h

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test-env.h`
- Purpose/config: standard OR1K test environment macros. `STANDARD_TEST_HEADER` installs `_start` in `.exception_vectors`, clears `r0`, and jumps to `test_startup`; `STANDARD_TEST_BODY` sets the stack, clears BSS, calls `start_tests`, and exits.
- Key symbols/deps/integration/risks: depends on `or1k-asm.h` and `or1k-asm-test.h`; `STANDARD_TEST_ENVIRONMENT` composes header/body but leaves room for pre-stack code injection. This file is the runtime backbone for nearly every OR1K test, so startup/section-layout bugs here have wide blast radius.
