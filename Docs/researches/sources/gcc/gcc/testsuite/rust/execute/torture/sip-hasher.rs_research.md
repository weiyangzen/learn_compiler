# Research: sources/gcc/gcc/testsuite/rust/execute/torture/sip-hasher.rs

## Purpose
Implements a standalone SipHash-style hasher to stress traits, macros, slices, intrinsics, and unsafe code generation.

## Important APIs/Data Structures
Primary data types include SliceComponents, PhantomData, State, Hasher, Sip13Rounds, Sip24Rounds, SipHasher13, SipHasher24. Important traits/lang-item scaffolding include Sized, Add, HasherTrait, Sip. Notable helper functions include wrapping_add, rotate_left, offset, add, to_le, as_ptr, get_unchecked, len. The file also depends on extern or intrinsic entry points such as wrapping_add, rotate_left, offset, transmute, size_of, copy_nonoverlapping, printf.

## Control Flow
`main` is the execution driver. Observable behavior is emitted through C FFI printing so DejaGnu can match exact output. Unsafe blocks are used where the test needs direct access to intrinsics, raw pointers, or FFI. The computation normalizes expected wrapped results so any arithmetic-lowering mistake becomes a nonzero exit code. The control flow compares bit reinterpretations to ensure layout-preserving casts behave consistently.

## Dependencies
Uses GCC Rust testsuite conventions such as `#![no_core]`, explicit lang items, and `dg-*` directives interpreted by DejaGnu. It directly declares Rust intrinsics, so correctness depends on frontend intrinsic recognition and backend lowering. It also depends on small C-library/FFI entry points to make behavior observable at runtime.

## Integration Points
Integrates with the GCC Rust execute harness rather than production libraries. Success is usually encoded as a zero return value or a specific printed output string that DejaGnu matches.

## Risks
The main risk areas are unsafe pointer/FFI paths, intrinsic lowering, macro parsing and expansion, layout assumptions during bit reinterpretation. Because these files are usually narrow regression tests, failures often point directly at compiler lowering or type-checking behavior rather than application logic.

## Test/Build Signals
`dg-output` expects specific runtime text. The file includes target gating via `dg-skip-if`.
