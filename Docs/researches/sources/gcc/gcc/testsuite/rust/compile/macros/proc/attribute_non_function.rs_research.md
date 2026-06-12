# Research: sources/gcc/gcc/testsuite/rust/compile/macros/proc/attribute_non_function.rs

## Purpose
This proc macro compile test uses a deliberately small Rust source file to exercise procedural attribute macro placement and visibility rules. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: InnerStruct, AliasedType, MyStruct, MyCurlyStruct, MyTupleStruct, MyEnum, MyUnion, MyTrait.
- Crate or item attributes present in the file: feature, no_core, proc_macro_attribute.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: inner, my_module.
- Imported paths that participate in the scenario: inner::InnerStruct.
- Foreign-interface surface touched by the file: extern crates my_extern_crate, extern ABIs C.
- `impl` blocks target these types or traits: MyStruct, MyTrait for MyStruct.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- Loop constructs in the body force gccrs to validate label handling, break/continue edges, and block expression typing.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core, proc_macro_attribute.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-frust-crate-type=proc-macro" }, #[proc_macro_attribute] // { dg-error "the .#.proc_macro_attribute.. attribute may only be used on bare functions" }, // { dg-error "the .#.proc_macro_attribute.. attribute may only be used on bare functions" "" { target *-*-* } .+1 }, // { dg-error "the .#.proc_macro_attribute.. attribute may only be used on bare functions" "" { target *-*-* } .-1 }, extern crate my_extern_crate; // { dg-error "unknown crate .my_extern_crate." }, // { dg-error "failed to locate crate .my_extern_crate." "" { target *-*-* } .-1 }.
- Path dependencies visible in source: inner::InnerStruct.
- External crates referenced by name: my_extern_crate.
- Local module names that the parser or resolver must connect: inner, my_module.

## Integration points
- The file integrates into the GCC Rust testsuite as a `proc macro compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules inner, my_module; imported paths inner::InnerStruct.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -frust-crate-type=proc-macro.
- Expected diagnostic failures: dg-error: the .#.proc_macro_attribute.. attribute may only be used on bare functions, dg-error: the .#.proc_macro_attribute.. attribute may only be used on bare functions" "" { target *-*-*, dg-error: unknown crate .my_extern_crate., dg-error: failed to locate crate .my_extern_crate." "" { target *-*-*.
