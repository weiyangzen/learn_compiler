# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-inval.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq-inval.s`
Purpose: negative test input for AVX512DQ-related instructions that must be rejected in this 32-bit context, either entirely or for specific operand/addressing combinations.

Important symbols/configuration: `_start` anchors the AT&T part, followed by `.intel_syntax noprefix` and a return to `.att_syntax prefix`. The file intentionally uses problematic forms: `vpextrq`/`vpinsrq` with EVEX markers, 64-bit-address forms like `[rax]` inside an i386 test, `vcvtqq2ps`/`vcvtuqq2ps` from `%rax`-based memory, and `vfpclasspd/ps` memory forms that are invalid here.

Dependencies/integration role: depends on the testsuite harness treating assembly failure as success for this case. It exercises parser rejection paths, feature/mode checks, and operand/address-size validation rather than encoding generation.

Risks/study notes: negative tests are brittle if diagnostics or accepted aliases change, and this file only samples a subset of invalid space. The most important reading is why each form is illegal in 32-bit mode: EVEX form restrictions, unsupported memory operand classes, and use of 64-bit registers in an i386 source file.
