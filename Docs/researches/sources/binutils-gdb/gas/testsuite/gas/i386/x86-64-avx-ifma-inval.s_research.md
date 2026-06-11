# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma-inval.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-ifma-inval.s`
- Purpose: negative test for AVX-IFMA availability by setting `.arch .noavx512ifma` and then assembling masked/high-register/ZMM `vpmadd52huq` forms.
- Dependencies/integration: depends on the assembler rejecting these mnemonics/forms under the disabled feature state; study note is that the chosen operands also probe EVEX-only traits, not just mnemonic gating.
