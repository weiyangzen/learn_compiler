# Research: sources/gcc/gcc/testsuite/rust/compile/torture/extern_mod2.rs

## Purpose
This compile torture test uses `extern_mod2.rs` to lock down attribute gates and compiler configuration handling. The source comment highlights the intent directly: This is "valid", and should only error out when parsing.

## Important APIs/data structures
- Callable items or macros defined here: main.
- Crate or item attributes present in the file: feature, no_core, path.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: not_a_valid_path, path_without_extra_equal, no_leading_equal, extra_spaces, empty_path, path_with_spaces, error, another_error.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core, path.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-w" }, #[path = ""] // { dg-error "path attributes must contain a filename" }, mod empty_path; // { dg-error "no candidate found" }, #[path = " "] // { dg-error "path attributes must contain a filename" }, mod path_with_spaces; // { dg-error "no candidate found" }, #[path] // { dg-error "path attributes must contain a filename" }, and 2 more.
- Local module names that the parser or resolver must connect: not_a_valid_path, path_without_extra_equal, no_leading_equal, extra_spaces, empty_path, path_with_spaces, error, another_error.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules not_a_valid_path, path_without_extra_equal, no_leading_equal, extra_spaces, empty_path, path_with_spaces, error, another_error; imported paths none.
- Entry points or helper items exposed to the harness include main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -w.
- Expected diagnostic failures: dg-error: path attributes must contain a filename, dg-error: no candidate found, dg-error: No such file or directory.
