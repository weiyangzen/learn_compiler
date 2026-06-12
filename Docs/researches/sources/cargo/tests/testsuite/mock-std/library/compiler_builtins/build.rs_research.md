# Research: sources/cargo/tests/testsuite/mock-std/library/compiler_builtins/build.rs

## Purpose
This build script emits mock metadata for the synthetic `compiler_builtins` crate.

## Important APIs/Data Structures
- `fn main()`
- `println!("cargo::metadata=compiler-rt=foo");`: emits build-script metadata using Cargo's structured output channel.

## Control Flow
At build-script execution time, `main` prints a single metadata directive and exits.

## Dependencies
- Depends on Cargo build-script protocol support for `cargo::metadata=...` lines.

## Integration Points
The output integrates with the `links = "compiler-rt"` declaration from the crate manifest, giving tests a way to observe how Cargo carries native-link metadata through sysroot-like crates.

## Risks
This file assumes the modern `cargo::metadata=` syntax is accepted in the test environment. If build-script metadata parsing changes, the fixture may silently stop exercising the intended path.

## Test/Build Signals
The signal is build-script execution plus downstream visibility of emitted metadata rather than any runtime behavior.
