# Research: sources/gcc/gcc/testsuite/rust/execute/torture/basic_partial_ord2.rs

## Purpose
This execute torture test uses `basic_partial_ord2.rs` to lock down match pattern parsing and type checking. The source comment highlights the intent directly: Needed impls for primitives.

## Important APIs/data structures
- Declared Rust types or traits: Option, PhantomData, StructuralPartialEq, StructuralEq, Sized, Ordering, PartialEq, Eq, and 3 more.
- Callable items or macros defined here: eq, ne, assert_receiver_is_total_eq, partial_cmp, lt, le, gt, ge, and 4 more.
- Lang items or builtin macro hooks referenced by attribute: phantom_data, structural_peq, structural_teq, sized, eq, partial_ord.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, lang_items.
- Module declarations used to shape visibility or path resolution: core, option, marker, cmp.
- Imported paths that participate in the scenario: super::marker::Sized, super::option::Option, core::cmp::{Eq, Ord, Ordering, PartialEq, PartialOrd}, core::option::Option.
- Foreign-interface surface touched by the file: extern ABIs C.
- `impl` blocks target these types or traits: PartialEq for i32, PartialOrd for i32, Eq for i32, Ord for i32, PartialEq for Bar, Eq for Bar, PartialOrd for Bar, Ord for Bar.
- Local bindings carrying the observable state in the test body: a, b, c.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- A `match` expression drives the core scenario, so pattern validation, arm typing, and exhaustiveness-related logic are central to the testcase.
- Loop constructs in the body force gccrs to validate label handling, break/continue edges, and block expression typing.
- For execute tests, runtime control reaches observable results through FFI printing.

## Dependencies
- Rust feature gates enabled here: no_core, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: /* { dg-output "<><=>=\r*" } */, /* { dg-options "-w" } */.
- Path dependencies visible in source: super::marker::Sized, super::option::Option, core::cmp::{Eq, Ord, Ordering, PartialEq, PartialOrd}, core::option::Option.
- Local module names that the parser or resolver must connect: core, option, marker, cmp.
- The executable path depends on a C ABI `printf` declaration rather than on the Rust standard library.

## Integration points
- The file integrates into the GCC Rust testsuite as a `execute torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Execute cases integrate frontend correctness with runtime behavior by compiling a tiny program and comparing stdout or process status against `dg-output` expectations.
- In-source modules and path references provide the local integration surface: modules core, option, marker, cmp; imported paths super::marker::Sized, super::option::Option, core::cmp::{Eq, Ord, Ordering, PartialEq, PartialOrd}, core::option::Option.
- Entry points or helper items exposed to the harness include eq, ne, assert_receiver_is_total_eq, partial_cmp, lt, le, gt, ge, and 4 more.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.
- Runtime-oriented tests can hide platform sensitivity in ABI details, stdout formatting, or inline assembly constraints.

## Test/build signals
- Harness mode is effectively `execute` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-options: -w.
- Runtime output expectations: dg-output: <><=>=\r*.
