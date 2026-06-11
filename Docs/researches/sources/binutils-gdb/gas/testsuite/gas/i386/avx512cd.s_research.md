# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd.s`
Purpose: positive coverage for 32-bit AVX512CD full-width `zmm` instructions. It focuses on conflict-detection, leading-zero-count, and mask-to-vector broadcast instructions.

Important symbols/configuration: label `cd:` anchors the section. The main mnemonics are `vpconflictd/q`, `vplzcntd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q`. The file explicitly checks masked and zero-masked destination variants, memory operands, broadcast memory forms `{1to16}` and `{1to8}`, and disp8 compression edges like `8128/8192`, `508/512`, and `1016/1024`. It also mirrors everything in Intel syntax after `.intel_syntax noprefix`.

Dependencies/integration role: depends on GAS recognizing AVX512CD-only opcodes, EVEX masking semantics, full-width `zmm` operand validation, and broadcast tuple rules. It serves as a narrow feature-suite companion to broader AVX512 tests.

Risks/study notes: coverage is feature-focused but small enough that omissions in uncommon forms could hide elsewhere. The broadcast boundary values reveal tuple-size-sensitive disp8 handling, which is likely a key implementation point in the assembler backend.
