# Research: sources/gcc/gcc/testsuite/rust/compile/torture/builtin_abort.rs

## Purpose
This compile torture test uses a deliberately small Rust source file to exercise visibility and privacy enforcement. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Callable items or macros defined here: abort, main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, rustc_attrs, intrinsics.
- Module declarations used to shape visibility or path resolution: intrinsics.
- Foreign-interface surface touched by the file: extern ABIs rust-intrinsic.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- `dg-final` directives add a post-compilation verification stage, usually by scanning generated assembly or debug records.

## Dependencies
- Rust feature gates enabled here: no_core, rustc_attrs, intrinsics.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-options "-fdump-tree-original" }, // { dg-final { scan-assembler-not "__builtin_abort\[^\"\]" } }, // { dg-final { scan-tree-dump "__builtin_abort" "original" } }.
- Local module names that the parser or resolver must connect: intrinsics.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules intrinsics; imported paths none.
- Entry points or helper items exposed to the harness include abort, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-options: -fdump-tree-original.
- Post-build verification directives: dg-final: { scan-assembler-not "__builtin_abort\[^\"\], dg-final: { scan-tree-dump "__builtin_abort" "original.
