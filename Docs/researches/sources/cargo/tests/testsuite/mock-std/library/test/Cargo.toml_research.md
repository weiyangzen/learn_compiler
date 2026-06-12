# Research: sources/cargo/tests/testsuite/mock-std/library/test/Cargo.toml

## Purpose
This manifest defines the mock `test` crate used in the synthetic sysroot fixture, including dependencies that model the real testing crate's relationship to `std`, panic runtime support, compiler builtins, and registry helpers.

## Important APIs/Data Structures
- `[package]` identity for crate `test`, version `0.1.0`, edition `2018`.
- `[dependencies]`
  `std = { path = "../std" }`
  `panic_unwind = { path = "../panic_unwind" }`
  `compiler_builtins = { path = "../compiler_builtins" }`
  `registry-dep-using-std = { version = "*", features = ['mockbuild'] }`

## Control Flow
Cargo resolves a mixed local/registry dependency graph that resembles a simplified version of the real test crate's environment.

## Dependencies
- Local mock sysroot crates `std`, `panic_unwind`, `compiler_builtins`.
- Registry helper crate `registry-dep-using-std`.

## Integration Points
This crate ties together several lower-level sysroot fixtures and acts as a higher-level consumer within the synthetic sysroot.

## Risks
It depends on both unstable runtime-style crates and external registry helpers, so it is sensitive to fixture drift on either side.

## Test/Build Signals
The relevant signal is successful end-to-end resolution of the combined sysroot and registry dependency graph.
