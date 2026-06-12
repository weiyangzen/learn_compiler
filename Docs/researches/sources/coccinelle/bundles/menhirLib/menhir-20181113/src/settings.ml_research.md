# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/settings.ml

## Purpose
This module parses Menhir's command line, validates combinations of flags, derives output filenames and modes, and exports the final immutable configuration values used by the rest of the toolchain.

## Important APIs/Data Structures
- Mode types drive most downstream branching: `token_type_mode`, `construction_mode`, `print_mode`, `preprocess_mode`, `infer_mode`, `suggestion`, and `dollars`.
- Mutable refs accumulate option state during parsing, such as `base`, `construction_mode`, `infer`, `inspection`, `table`, `filenames`, and logging/timing flags.
- `options` is the `Arg.align` table that maps command-line flags to mutations and helper functions like `codeonly`, `enable_infer`, and `set_compile_errors`.
- The exported values at the bottom reify the final configuration, for example `filenames`, `base`, `token_type_mode`, `trace`, `table`, `inspection`, `compare_errors`, and `infer`.

## Control Flow
- The module initializes defaults, then overrides `stdlib_path` from `MENHIR_STDLIB` if present.
- `Arg.parse` mutates the global refs through the `options` table and accumulates input filenames via `insert`.
- After parsing, several early-exit phases can stop execution: `--version`, suggestion flags, and invalid combinations such as `--inspection` without `--table`.
- Final export logic derives `base`, prepends `standard.mly` unless disabled, normalizes `compare_errors`, and suppresses `IMInfer` when parser generation will be skipped anyway.

## Dependencies
- Uses `Arg`, `Printf`, `Sys`, `Filename`, and environment access from the OCaml standard library.
- Relies on `StringSet` to deduplicate command-line filenames and ignored tokens.
- Reads installation-time data from `Installation` and version text from `Version`.

## Integration Points
- Every major phase in Menhir reads these exported constants instead of reparsing command-line state.
- `tokenType.ml`, `time.ml`, and `tableBackend.ml` all branch on options defined here, so this module effectively shapes code generation, tracing, inference, and runtime support.
- `stdlib_filename` and `filenames` determine which grammars are fed into front-end processing.

## Risks
- The module uses top-level side effects extensively; any consumer that links it also triggers argument parsing and exit behavior.
- Several option interactions are enforced imperatively, so new flags can easily create inconsistent states if validation is not updated alongside the parser.
- `base` inference assumes `.mly` or `.vy` suffix conventions and exits on multi-file input without an explicit `--base`.

## Test/Build Signals
- Many comments document option compatibility and legacy behavior, especially around inference and suggestion flags.
- The module contains explicit error messages and process exits for invalid combinations, which are the main observable contracts to regression-test.
- Because exported values are computed at module initialization time, integration tests that invoke Menhir with real CLI arguments are more meaningful than isolated unit tests.
