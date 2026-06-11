# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl-opts.s

Source group: `group-000232-fcfc8dd3aaaf`
Grouped report: `Docs/researches/groups/group-000232-fcfc8dd3aaaf_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw_vl-opts.s`
Purpose: focused GAS i386 tests for 32-bit AVX-512BW+VL `vmovdqu8` and `vmovdqu16` forms, specifically exercising the plain mnemonic and the `.s` variant called out in comments as “swap instructions”.

Important symbols/configuration: only `.text` and `_start` are defined. The file covers XMM and YMM register forms, writemask use (`{%k7}` / `{k7}`), zero-masking (`{z}`), and both AT&T syntax first and `.intel_syntax noprefix` second. The only instruction families present are `vmovdqu8` and `vmovdqu16`, each repeated with and without `.s`.

Dependencies: depends on GAS’s i386 frontend understanding EVEX/AVX-512BW+VL encodings, mask syntax, zeroing syntax, 32-bit mode register/address rules, and dual parser support for AT&T and Intel syntaxes.

Integration role: this is a narrow assembler regression/acceptance test. It validates that operand parsing and emitted encodings remain stable for masked vector move forms under AVX-512BW+VL, including whatever special handling `.s` requires.

Risks: the file is intentionally repetitive and contains no visible expected-output oracle here, so correctness depends on unseen testsuite companions. Because it only uses register-register forms, it does not cover memory operands, displacement compression, or error cases. If `.s` semantics change in the assembler, this file alone may not explain why.

Study notes: read this as a syntax/encoding matrix, not executable logic. The duplication across AT&T and Intel syntax is deliberate. The signal is the coverage axes: element width (`8` vs `16`), vector width (`xmm` vs `ymm`), masking, zeroing, and `.s` suffix acceptance.
