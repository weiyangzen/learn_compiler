# Research: sources/gcc/gcc/rust/checks/errors/borrowck/rust-borrow-checker.cc

## Purpose
This file is the top-level driver for GCC Rust borrow checking. It discovers checkable HIR functions, builds BIR, optionally dumps intermediate artifacts, runs Polonius, and emits diagnostics.

## Important APIs/Data Structures
- `dump_function_bir(...)` writes a textual BIR dump.
- `BorrowChecker::go(HIR::Crate&)` orchestrates the whole pass.
- It uses `FunctionCollector`, `BIR::Builder`, `BIR::FactCollector`, `Polonius::polonius_run`, and `BorrowCheckerDiagnostics`.

## Control Flow
- If dumping is enabled, it creates `bir_dump` and `nll_facts_gccrs` directories and looks up the crate name.
- It collects HIR functions and closures, then loops over functions:
  - build BIR
  - optionally dump BIR
  - collect Polonius facts
  - optionally dump each fact relation to `.facts` files
  - run Polonius
  - convert FFI results to vectors
  - free Polonius-owned result buffers
  - report diagnostics
- Closures are collected but currently produce a `rust_sorry_at` message.

## Dependencies
- Depends on the BIR builder/dumper/fact collector, Polonius runtime, function collection, diagnostics, mappings, and filesystem calls like `mkdir`.

## Integration Points
- This is the public implementation behind `HIR::BorrowChecker`.
- Debug dumping makes it a useful integration checkpoint when validating BIR structure or Polonius facts.

## Risks
- Closure borrow checking is explicitly unimplemented.
- The driver assumes filesystem side effects succeed when dump mode is on.
- Manual memory management for Polonius result buffers is error-prone if the FFI contract changes.

## Test/Build Signals
- `enable_dump_bir` provides strong manual debugging signals through `.bir.dump` and `.facts` artifacts.
- End-to-end borrow-checker tests exercise this file indirectly by compiling crates and checking diagnostics.
