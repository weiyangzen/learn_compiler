# Research: sources/gcc/gcc/testsuite/rust/execute/torture/str-layout1.rs

## Purpose
Checks that `str` length is recovered correctly from manual slice metadata handling.

## Important APIs/Data Structures
Primary data types include FatPtr. Important traits/lang-item scaffolding include Sized. Notable helper functions include transmute, printf, len, as_bytes. The file also depends on extern or intrinsic entry points such as transmute, printf.

## Control Flow
`main` is the execution driver. Observable behavior is emitted through C FFI printing so DejaGnu can match exact output. Unsafe blocks are used where the test needs direct access to intrinsics, raw pointers, or FFI. The control flow compares bit reinterpretations to ensure layout-preserving casts behave consistently.

## Dependencies
Uses GCC Rust testsuite conventions such as `#![no_core]`, explicit lang items, and `dg-*` directives interpreted by DejaGnu. It directly declares Rust intrinsics, so correctness depends on frontend intrinsic recognition and backend lowering. It also depends on small C-library/FFI entry points to make behavior observable at runtime.

## Integration Points
Integrates with the GCC Rust execute harness rather than production libraries. Success is usually encoded as a zero return value or a specific printed output string that DejaGnu matches.

## Risks
The main risk areas are unsafe pointer/FFI paths, intrinsic lowering, layout assumptions during bit reinterpretation, DST/fat-pointer layout assumptions. Because these files are usually narrow regression tests, failures often point directly at compiler lowering or type-checking behavior rather than application logic.

## Test/Build Signals
`dg-output` expects specific runtime text.
