# Research: sources/binutils-gdb/gold/testsuite/aarch64_pr23870_foo.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_foo.c`
Defines `foo(int (*bar)(void))`, a callback-based verifier that returns success only if `bar()` yields `0x55`. It depends only on the function-pointer ABI and integrates with `aarch64_pr23870_main.S`; the test isolates whether an address materialized in assembly actually calls the intended function.
