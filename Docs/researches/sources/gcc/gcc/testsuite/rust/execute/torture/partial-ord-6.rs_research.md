# Research: sources/gcc/gcc/testsuite/rust/execute/torture/partial-ord-6.rs

## Purpose
Exercises derived comparison traits in a hand-built `no_core` environment, especially enum and struct ordering semantics.

## Important APIs/Data Structures
Primary data types include PhantomData, Bar, BarFull, Option, Ordering, Foo. Important traits/lang-item scaffolding include StructuralPartialEq, StructuralEq, Sized, PartialEq, Eq, is, PartialOrd, Ord. Notable helper functions include eq, ne, assert_receiver_is_total_eq, partial_cmp, lt, le, gt, ge. The file also depends on extern or intrinsic entry points such as discriminant_value, puts.

## Control Flow
`main` is the execution driver. It uses `match` to steer success through specific pattern or ordering branches. Observable behavior is emitted through C FFI printing so DejaGnu can match exact output. Unsafe blocks are used where the test needs direct access to intrinsics, raw pointers, or FFI.

## Dependencies
Uses GCC Rust testsuite conventions such as `#![no_core]`, explicit lang items, and `dg-*` directives interpreted by DejaGnu. It directly declares Rust intrinsics, so correctness depends on frontend intrinsic recognition and backend lowering. It also depends on small C-library/FFI entry points to make behavior observable at runtime.

## Integration Points
Integrates with the GCC Rust execute harness rather than production libraries. Success is usually encoded as a zero return value or a specific printed output string that DejaGnu matches.

## Risks
The main risk areas are unsafe pointer/FFI paths, intrinsic lowering, derived trait expansion and code generation. Because these files are usually narrow regression tests, failures often point directly at compiler lowering or type-checking behavior rather than application logic.

## Test/Build Signals
`dg-output` expects specific runtime text.
