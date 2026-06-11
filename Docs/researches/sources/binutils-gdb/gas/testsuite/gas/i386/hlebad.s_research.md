# Research: sources/binutils-gdb/gas/testsuite/gas/i386/hlebad.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/hlebad.s`
Purpose: negative GAS testcase for unsupported/illegal HLE prefix use in 32-bit mode, covering `xacquire`/`xrelease` on many operand forms and both AT&T and Intel syntaxes. Important symbols/config: `_start`, `.allow_index_reg`, `.intel_syntax noprefix`; dependencies/integration: standalone testsuite input for i386 parser/encoder and prefix-order validation (`xacquire lock`, `lock xacquire`); risks/study notes: broad matrix is intentionally repetitive, so the interesting part is which combinations are memory-only vs register/immediate and which diagnostics are expected for prefix legality rather than opcode spelling.
