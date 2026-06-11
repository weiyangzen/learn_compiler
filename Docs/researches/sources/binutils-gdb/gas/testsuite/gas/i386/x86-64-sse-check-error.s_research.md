# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse-check-error.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse-check-error.s`
Purpose: wrapper that includes `sse-check.s` for the error-path variant of that corpus. Important items: `.include "sse-check.s"`. Dependencies: external include file not shown. Integration role: testsuite reuse of shared SSE checks under an error-expected harness. Risks/study notes: visible source alone does not reveal the instruction set under test.
