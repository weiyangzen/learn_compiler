# Research: sources/gcc/gcc/testsuite/rust/compile/torture/intrinsics-5.rs

## Purpose
This compile torture test uses `intrinsics-5.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: Empty..

## Important APIs/data structures
- Declared Rust types or traits: Sized, Clone, Copy, VeryLargeType.
- Callable items or macros defined here: clone, clone_from, atomic_store_seqcst, new, main, impl_clone, impl_copy.
- Lang items or builtin macro hooks referenced by attribute: sized, clone, copy.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, intrinsics, lang_items.
- Module declarations used to shape visibility or path resolution: impls, copy_impls.
- Imported paths that participate in the scenario: super::Clone, super::Copy.
- Foreign-interface surface touched by the file: extern ABIs rust-intrinsic.
- `impl` blocks target these types or traits: Clone for $t, Copy for $t, VeryLargeType, Clone for VeryLargeType, Copy for VeryLargeType.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- Loop constructs in the body force gccrs to validate label handling, break/continue edges, and block expression typing.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core, intrinsics, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-error "atomic intrinsics can only be used with basic integer types .got .VeryLargeType.." "" { target *-*-* } .-1 }, // { dg-error "atomic intrinsics can only be used with basic integer types .got .bool.." "" { target *-*-* } .-2 }.
- Path dependencies visible in source: super::Clone, super::Copy.
- Local module names that the parser or resolver must connect: impls, copy_impls.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules impls, copy_impls; imported paths super::Clone, super::Copy.
- Entry points or helper items exposed to the harness include clone, clone_from, atomic_store_seqcst, new, main, impl_clone, impl_copy.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: atomic intrinsics can only be used with basic integer types .got .VeryLargeType.." "" { target *-*-*, dg-error: atomic intrinsics can only be used with basic integer types .got .bool.." "" { target *-*-*.
