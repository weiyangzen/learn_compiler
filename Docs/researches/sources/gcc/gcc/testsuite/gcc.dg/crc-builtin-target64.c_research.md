# Research: sources/gcc/gcc/testsuite/gcc.dg/crc-builtin-target64.c

## Purpose
This file is a GCC `gcc.dg` testcase for CRC builtin expansion, optab selection, and dump-level verification of chosen polynomial support. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The executable surface is concentrated in crc8_data8, crc16_data8, crc16_data16, crc32_data8, crc32_data16, crc32_data32, and 4 more. DejaGnu metadata narrows the contract with dg-do: compile { target lp64, dg-additional-options: -fdump-rtl-expand-details, dg-require-effective-target: int32plus, dg-final: { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_16_polynomial_0x1021" "expand, { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_32_polynomial_0x4002123" "expand, { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_64_polynomial_0x40021234002123" "expand.

## Important APIs/Data Structures
- Function definitions under test: crc8_data8, crc16_data8, crc16_data16, crc32_data8, crc32_data16, crc32_data32, and 4 more.
- Declared helper or external entry points: __builtin_crc8_data8, __builtin_crc16_data8, __builtin_crc16_data16, __builtin_crc32_data8, __builtin_crc32_data16, __builtin_crc32_data32, and 4 more.
- Compiler builtins referenced explicitly: __builtin_crc8_data8, __builtin_crc16_data8, __builtin_crc16_data16, __builtin_crc32_data8, __builtin_crc32_data16, __builtin_crc32_data32, and 4 more.

## Control Flow
Control reaches the interesting behavior through crc8_data8, crc16_data8, crc16_data16, crc32_data8, crc32_data16, crc32_data32, and 4 more. Visible control constructs include 3 `for` occurrences, 10 `return` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching. Each wrapper function isolates one builtin call so expand-time recognition can be matched back to a single polynomial/data-width combination.

## Dependencies
- Header dependencies: <stdint.h>.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- GCC builtin dependencies: __builtin_crc8_data8, __builtin_crc16_data8, __builtin_crc16_data16, __builtin_crc32_data8, __builtin_crc32_data16, __builtin_crc32_data32, and 4 more.
- Harness dependencies from directives: dg-do: compile { target lp64, dg-additional-options: -fdump-rtl-expand-details, dg-require-effective-target: int32plus, dg-final: { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_16_polynomial_0x1021" "expand, { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_32_polynomial_0x4002123" "expand, { scan-rtl-dump ";; (?:using optab for|emitting crc table) crc_64_polynomial_0x40021234002123" "expand.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Target gating is explicit, which prevents false failures on configurations lacking the required backend hook, debug format, or platform ABI. CRC tests integrate front-end builtin parsing with middle-end expansion decisions, and some variants validate that the backend chooses optabs instead of fallback tables or vice versa. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/crc-builtin-target64.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Direct builtin coverage is tightly coupled to GCC folding and lowering rules, so backend or middle-end refactors can break the testcase without affecting normal source patterns.

## Test/Build Signals
Build/test signal summary: 61 source lines, 1512 bytes, 4 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
