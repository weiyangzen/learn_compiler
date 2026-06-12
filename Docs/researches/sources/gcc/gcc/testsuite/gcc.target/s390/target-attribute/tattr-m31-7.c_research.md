# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-7.c

## Purpose
This DejaGnu assembly test verifies that the s390 `target` function attribute and `#pragma GCC target` correctly override the `stack-guard` machine option when compiling in 31-bit mode (`! lp64`). The file starts from a command-line default of `-mstack-guard=0`, then checks explicit overrides to `stack-guard=16`, reversion to `stack-guard=0`, and precedence when the same option is repeated in different orders.

## Important APIs/Data Structures
- `__attribute__ ((target ("stack-guard=...")))`: applies per-function target-option overrides.
- `#pragma GCC target ("stack-guard=...")`: applies target-option overrides to subsequent declarations.
- `#pragma GCC reset_options`: restores the translation-unit baseline after pragma-based overrides.
- DejaGnu directives:
  - `dg-do assemble`: compile to assembly only.
  - `dg-require-effective-target target_attribute`: skip unless the compiler supports the `target` attribute.
  - `dg-final { scan-assembler ... }`: assert emitted option markers in saved assembly.
- The test uses empty functions as minimal carriers for option state; there are no runtime data structures.

## Control Flow
The source is organized into repeated validation phases rather than runtime logic. A baseline function confirms the command-line defaults. Attribute-based functions then test direct override, default restoration in following functions, and "last option wins" behavior for duplicated `stack-guard` entries. A matching pragma section checks that pragma scopes alter subsequent functions and that `reset_options` restores the original `-mstack-guard=0` baseline. The file also includes mixed pragma-plus-attribute cases later in the source, exercising precedence when both mechanisms specify the same option family.

## Dependencies
- GCC s390 backend support for `-m31` and `stack-guard` handling.
- DejaGnu testsuite infrastructure and `scan-assembler`.
- `-save-temps -mdebug`, which cause assembly to retain the `fn:` metadata strings used by the scans.
- Effective-target detection for `target_attribute`.

## Integration Points
- Integrates with the GCC testsuite under `gcc.target/s390/target-attribute`, one file in a broader matrix that sweeps many s390 target options.
- Validates the compiler path that merges command-line options, pragma state, and per-function `target` attributes into function-specific backend settings.
- Relies on stable debug/annotation output conventions such as `sg0` and `sg16` markers appearing alongside each function.

## Risks
- The test is tightly coupled to backend-emitted mnemonic markers; harmless formatting or debug annotation changes can break it.
- It assumes the exact encoding of `stack-guard` state in assembly comments remains `sg0`/`sg16`.
- Because functions are empty, the test only proves option propagation metadata, not behavioral effects of stack-guard code generation.
- Mixed pragma/attribute coverage is implicit and can be easy to miss when maintaining the file because the source is mostly repetitive boilerplate.

## Test/Build Signals
- Build gate: only runs for non-LP64 s390 targets.
- Compile mode: assemble-only with explicit s390 tuning flags such as `-m31`, `-march=z13`, and `-mtune=z10`.
- Success signal: every `scan-assembler` check finds the expected baseline markers plus the correct `sg` value for each function.
- Failure signal: missing or wrong `sg` markers indicate that option override ordering or scope restoration regressed.
