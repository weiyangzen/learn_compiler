# Research: sources/gcc/gcc/testsuite/gcc.dg/crc-non-cst-poly-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for CRC builtin diagnostics for non-constant polynomials. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `PR middle-end/120709`. The executable surface is concentrated in crc8_data8. DejaGnu metadata narrows the contract with dg-do: compile, dg-error: must be a constant.

## Important APIs/Data Structures
- Function definitions under test: crc8_data8.
- Declared helper or external entry points: __builtin_rev_crc32_data8.
- Typedef names that carry layout or debug-info expectations: uint8_t.
- Compiler builtins referenced explicitly: __builtin_rev_crc32_data8.

## Control Flow
Control reaches the interesting behavior through crc8_data8. Visible control constructs include 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching. Each wrapper function isolates one builtin call so expand-time recognition can be matched back to a single polynomial/data-width combination.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- GCC builtin dependencies: __builtin_rev_crc32_data8.
- Harness dependencies from directives: dg-do: compile, dg-error: must be a constant.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. CRC tests integrate front-end builtin parsing with middle-end expansion decisions, and some variants validate that the backend chooses optabs instead of fallback tables or vice versa. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/crc-non-cst-poly-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Direct builtin coverage is tightly coupled to GCC folding and lowering rules, so backend or middle-end refactors can break the testcase without affecting normal source patterns. Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes.

## Test/Build Signals
Build/test signal summary: 11 source lines, 341 bytes, 2 directive categories, harness mode `compile`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
