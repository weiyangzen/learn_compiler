# Research: sources/gcc/gcc/opth-gen.awk

## Purpose
`opth-gen.awk` generates the main options header, including `struct gcc_options`, the save/restore structs, option-code enums, language-mask macros, target-mask macros, and declarations for the auto-generated option helpers.

## Important APIs/data structures
- Generated top-level data structures are `struct gcc_options` and `struct cl_optimization`/`struct cl_target_option`.
- Generated enums/macros include `enum opt_code`, `CL_<lang>` bits, `CL_LANG_ALL`, `MASK_*`, `OPTION_MASK_*`, and `TARGET_*` access macros.
- The script emits declarations for `common_handle_option_auto`, per-language auto-handlers, `cpp_handle_option_auto`, and the save/restore APIs.

## Control flow
- The generator runs entirely in `END`.
- It emits the main option-storage struct first, walking `n_extra_vars` and unique `Var()` options.
- It then builds optimization and target snapshot structs, emits function prototypes, generates mask macros, generates `enum opt_code`, and finally emits optional cpp reason mappings.

## Dependencies
- Depends on the parsed option database from `opt-functions.awk` and `opt-read.awk`.
- Generated header includes `flag-types.h` plus any extra headers supplied by the option records.

## Integration points
- Runtime option parsing in `sources/gcc/gcc/opts-common.cc` and `sources/gcc/gcc/opts-global.cc` consumes the generated `cl_options`, `enum opt_code`, language flags, and storage layouts.
- `sources/gcc/gcc/optc-gen.awk` and `sources/gcc/gcc/optc-save-gen.awk` generate the companion implementations for many of the declarations emitted here.

## Risks
- This file is the contract point between generator output and runtime code; layout or enum drift is high impact.
- Target-mask generation has explicit count limits and emits `#error` when masks exceed supported width.
- Alias and ignored options are intentionally omitted from parts of `enum opt_code`, so consumers must respect those conventions.

## Test/build signals
- Successful compilation of all option-processing code is the main build signal.
- Generator-time `#error` emissions provide strong validation for malformed option descriptions, but there are no local selftests in the script itself.
