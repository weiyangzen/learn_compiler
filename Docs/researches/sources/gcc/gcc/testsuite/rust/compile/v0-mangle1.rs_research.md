# Research: sources/gcc/gcc/testsuite/rust/compile/v0-mangle1.rs

## Purpose
This compile test uses `v0-mangle1.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: name starting with underscore..

## Important APIs/data structures
- Declared Rust types or traits: Sized, S.
- Callable items or macros defined here: foo, bar, baz, _uc, generic1, generic2, main.
- Lang items or builtin macro hooks referenced by attribute: sized.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, lang_items.
- Module declarations used to shape visibility or path resolution: module_a, module_b.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.
- `dg-final` directives add a post-compilation verification stage, usually by scanning generated assembly or debug records.

## Dependencies
- Rust feature gates enabled here: no_core, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options -frust-mangling=v0 }, struct S; // { dg-warning "struct is never constructed" }, // { dg-final { scan-assembler "_R.*NvC.*10v0_mangle13foo" } }, // { dg-final { scan-assembler "_R.*NvNtC.*10v0_mangle18module_a3bar" } }, // { dg-final { scan-assembler "_R.*NvNtNtC.*10v0_mangle18module_a8module_b3baz" } }, // { dg-final { scan-assembler "_R.*NvC.*10v0_mangle13__uc" } }, and 6 more.
- Local module names that the parser or resolver must connect: module_a, module_b.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules module_a, module_b; imported paths none.
- Entry points or helper items exposed to the harness include foo, bar, baz, _uc, generic1, generic2, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -frust-mangling=v0.
- Expected warnings: dg-warning: struct is never constructed.
- Post-build verification directives: dg-final: { scan-assembler "_R.*NvC.*10v0_mangle13foo, dg-final: { scan-assembler "_R.*NvNtC.*10v0_mangle18module_a3bar, dg-final: { scan-assembler "_R.*NvNtNtC.*10v0_mangle18module_a8module_b3baz, dg-final: { scan-assembler "_R.*NvC.*10v0_mangle13__uc, and 6 more.
