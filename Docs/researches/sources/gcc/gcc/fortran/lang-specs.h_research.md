# Research: sources/gcc/gcc/fortran/lang-specs.h

## Purpose

`lang-specs.h` contributes GNU Fortran language-driver specifications to GCC's `default_compilers` table. It maps Fortran file extensions to driver actions and defines how the GCC driver invokes `f951`, preprocessing, and assembly for fixed-form and free-form Fortran sources.

## Important APIs and Data Structures

- Driver-spec macros:
  - `CPP_ONLY_OPTIONS`
  - `CPP_FORWARD_OPTIONS`
  - `F951_CPP_OPTIONS`
  - `TARGET_F951_OPTIONS`
  - `F951_OPTIONS`
  - `F951_SOURCE_FORM`
  - `F951_CPP_EXTENSION`
- The main data structure is the list of `{suffix, spec-name, ...}` entries consumed by GCC driver tables.
- Recognized suffix groups:
  - fixed-form with preprocessing: `.F`, `.FOR`, `.FTN`, `.fpp`, `.FPP`
  - fixed-form without preprocessing: `.f`, `.for`, `.ftn`, `.fi`
  - free-form with preprocessing: `.F90`, `.F95`, `.F03`, `.F08`
  - free-form without preprocessing: `.f90`, `.f95`, `.f03`, `.f08`, `.fii`
- Spec actions dispatch to pseudo-languages such as `@f77-cpp-input`, `@f77`, `@f95-cpp-input`, and `@f95`.

## Control Flow

The control flow is GCC driver-spec evaluation rather than C++ execution:

- File suffix selection chooses one of the registered pseudo-languages.
- The pseudo-language spec expands to a `f951` invocation with appropriate flags.
- Preprocessing paths use `-cpp=%g<ext>` and feed in `cpp_unique_options`, debug options, and selected preprocessor forwarding flags.
- Non-preprocessing paths still forward include/dependency options with `CPP_FORWARD_OPTIONS`.
- `F951_OPTIONS` adds the intrinsic modules path and, unless `-fsyntax-only` is active, invokes the assembler stage through `%(invoke_as)`.
- Fixed-form entries force `-ffixed-form` unless `-ffree-form` is explicitly passed.
- The spec explicitly errors on `-E` without `-cpp` for normal `.f`/`.f90` flows.

## Dependencies

- Depends on GCC driver spec syntax and the `default_compilers` integration point mentioned in the file comment.
- Assumes driver-side macros such as `%(cc1_options)`, `%(cpp_unique_options)`, `%(cpp_debug_options)`, and `%(invoke_as)` exist.
- Integrates target-specific extra options through `TARGET_F951_OPTIONS`.
- Uses the installed intrinsic module directory via `-fintrinsic-modules-path finclude%s`.

## Integration Points

- This file is the bridge between generic GCC driver dispatch and the Fortran frontend executable `f951`.
- It integrates preprocessing behavior with file-form detection, distinguishing legacy fixed-form and modern free-form source handling.
- The `%g` temporary-file extension logic (`.fi` and `.fii`) coordinates driver-managed intermediate files with `f951` consumption.
- The `-fintrinsic-modules-path` injection ties driver invocation to the frontend's intrinsic module lookup at compile time.

## Risks

- Driver specs are stringly typed and difficult to validate locally; small formatting mistakes can break invocation paths for whole classes of files.
- Suffix handling is duplicated across fixed-form and free-form flows, so updates must stay consistent across multiple spec entries.
- The split between preprocessing and non-preprocessing paths can cause behavior drift if options are added to one path but not the other.
- Because this file sits in the driver layer, regressions often appear as invocation failures or wrong command-line forwarding rather than compiler-internal errors.

## Test and Build Signals

- The file comment says it contributes to GCC's `default_compilers` array, so successful driver builds are a direct build signal.
- End-to-end driver tests should cover each registered suffix, `-cpp` versus non-`-cpp`, `-E`, `-M`/`-MM`, fixed-form forcing, and `-fsyntax-only`.
- The explicit diagnostic for `-E` without `-cpp` is a good negative test target.
- There is no standalone runtime logic to unit test apart from GCC driver invocation behavior.
- I did not run a local build or tests for this report.
