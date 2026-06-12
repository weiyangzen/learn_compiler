# Research: sources/gcc/gcc/testsuite/rust/compile/torture/issue-1432.rs

## Purpose
This compile torture test uses `issue-1432.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: intrinsics::wrapping_add(self, rhs).

## Important APIs/data structures
- Declared Rust types or traits: Sized.
- Callable items or macros defined here: wrapping_add, rotate_left, rotate_right, offset, transmute, size_of, to_le, impl_uint.
- Lang items or builtin macro hooks referenced by attribute: sized.
- Crate or item attributes present in the file: feature, no_core, rustc_const_stable, cfg.
- Feature gates enabled in this testcase: no_core, intrinsics, lang_items.
- Module declarations used to shape visibility or path resolution: intrinsics, mem.
- Foreign-interface surface touched by the file: extern ABIs rust-intrinsic.
- `impl` blocks target these types or traits: $ty.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core, intrinsics, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core, rustc_const_stable, cfg.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-w" }.
- Local module names that the parser or resolver must connect: intrinsics, mem.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules intrinsics, mem; imported paths none.
- Entry points or helper items exposed to the harness include wrapping_add, rotate_left, rotate_right, offset, transmute, size_of, to_le, impl_uint.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -w.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
