# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512er.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512er.s`
Purpose: broad 32-bit AVX512ER syntax/encoding corpus covering both normal and `{sae}` forms.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. It tests `vexp2*`, `vrcp28*`, and `vrsqrt28*` across ZMM vector and scalar XMM forms, with mask use on eligible destinations. Memory operands cover ordinary addressing, large indexed offsets, broadcast forms like `{1to16}`/`{1to8}`, and compressed-disp boundary values such as `8128/8192`, `508/512`, and `1016/1024`.

Dependencies: relies on GAS EVEX support for AVX512ER, mask parsing, SAE parsing, compressed displacement scaling, and mirrored AT&T/Intel syntax handling.

Integration role: complements the RCIG-only file by checking the full accepted operand space for AVX512ER in 32-bit mode.

Risks: like most tests here, it is source-only and positive-only. The file validates assembler acceptance and encoding paths, but visible content does not check objdump round-trip or invalid combinations.

Study notes: the structure is regular by instruction family. The disp8 thresholds differ by element size, so the numeric offsets are part of the test signal, not arbitrary constants.
