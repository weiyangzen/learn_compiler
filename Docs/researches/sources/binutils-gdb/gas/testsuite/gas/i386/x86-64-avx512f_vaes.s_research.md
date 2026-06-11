# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vaes.s

Source group: `group-000246-df59e13251a6`
Grouped report: `Docs/researches/groups/group-000246-df59e13251a6_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vaes.s`
Purpose: positive assembler coverage for 64-bit AVX-512 VAES instructions using full-width `zmm` operands in both AT&T and Intel syntaxes.

Important symbols/configuration:
- `_start` is the only symbol and is just a container for test cases.
- Covered mnemonics: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`.
- Each mnemonic is tested with register-register-register form plus memory-source form, including a `Disp8`-annotated compressed displacement case.
- `.intel_syntax noprefix` switches syntax mid-file to validate parser symmetry.

Dependencies:
- Depends on GAS EVEX/AVX-512 instruction definitions for VAES, ZMM register classes, and x86-64 addressing parsing.
- No masking or broadcast syntax is exercised here; the dependency surface is narrower than in the GFNI file.

Integration role:
- Provides compact coverage for the VAES subset, mainly validating that the assembler accepts the expected operand shapes and emits encodings for both syntax families.

Risks:
- No masked `{k}` or `{z}` forms are tested, so parser/encoder regressions there would not be caught by this file.
- Only ZMM-width forms appear; VL behavior is intentionally outside scope.
- Memory coverage is minimal: one indexed address and one compressed-displacement boundary per mnemonic.

Study notes:
- This file is structurally simpler than the GFNI test: no immediates, no broadcasts, no masking.
- The repeated pattern across encrypt/decrypt and `last`/non-`last` forms makes it useful for spotting instruction-table inconsistencies.
