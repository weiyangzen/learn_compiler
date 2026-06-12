# Research: sources/gcc/gcc/testsuite/rust/execute/torture/slice-magic2.rs

## Purpose
Reconstructs slice fat-pointer and indexing machinery to validate range slicing without libcore.

## Important APIs/Data Structures
Primary data types include FatPtr, Range. Important traits/lang-item scaffolding include Sized, Index, SliceIndex. Notable helper functions include offset, len, as_ptr, add, slice_from_raw_parts, index, get_unchecked. The file also depends on extern or intrinsic entry points such as offset.

## Control Flow
`main` is the execution driver. Success is mostly encoded as a zero return value rather than printed output. Unsafe blocks are used where the test needs direct access to intrinsics, raw pointers, or FFI. The key flow reconstructs a slice fat pointer and then exercises indexing or slicing syntax against it.

## Dependencies
Uses GCC Rust testsuite conventions such as `#![no_core]`, explicit lang items, and `dg-*` directives interpreted by DejaGnu. It directly declares Rust intrinsics, so correctness depends on frontend intrinsic recognition and backend lowering.

## Integration Points
Integrates with the GCC Rust execute harness rather than production libraries. Success is usually encoded as a zero return value or a specific printed output string that DejaGnu matches.

## Risks
The main risk areas are unsafe pointer/FFI paths, intrinsic lowering, DST/fat-pointer layout assumptions. Because these files are usually narrow regression tests, failures often point directly at compiler lowering or type-checking behavior rather than application logic.

## Test/Build Signals
The main signal is successful compilation, linkage, and a zero process exit code.
