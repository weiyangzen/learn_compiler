# Research: sources/gcc/gcc/testsuite/rust/compile/torture/uninit-intrinsic-1.rs

## Purpose
This compile torture test uses `uninit-intrinsic-1.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: FIXME ^^ above is a bad-warning.

## Important APIs/data structures
- Declared Rust types or traits: Sized, Foo.
- Callable items or macros defined here: uninit, uninitialized, new.
- Lang items or builtin macro hooks referenced by attribute: sized.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, intrinsics, lang_items.
- Module declarations used to shape visibility or path resolution: intrinsics, mem.
- Foreign-interface surface touched by the file: extern ABIs rust-intrinsic.
- `impl` blocks target these types or traits: Foo.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core, intrinsics, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-warning "struct is never constructed: .Foo." "" { target *-*-* } .-1 }.
- Local module names that the parser or resolver must connect: intrinsics, mem.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules intrinsics, mem; imported paths none.
- Entry points or helper items exposed to the harness include uninit, uninitialized, new.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected warnings: dg-warning: struct is never constructed: .Foo." "" { target *-*-*.
