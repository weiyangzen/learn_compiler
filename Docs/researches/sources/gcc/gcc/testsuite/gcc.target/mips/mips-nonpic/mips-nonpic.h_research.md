# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/mips-nonpic.h

## Purpose
Define the shared counters and cross-module function prototypes used by every PIC/non-PIC linkage test in this directory.

## Important APIs/Data Structures
Global state or fixtures: `hit_pic_addr`, `hit_pic_addr_call`, `hit_pic_nothing`, `hit_pic_call`, `hit_nonpic_addr`, `hit_nonpic_addr_call`.
External integration symbols: `nonpic_addr`, `nonpic_call`, `nonpic_addr_call`, `nonpic_nothing`, `nonpic_receive_fn_addr`, `pic_addr`.

## Control Flow
This file has no executable control flow. It centralizes declarations so every object in the PIC/non-PIC matrix shares the same globals and function signatures.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Uses `abort` as the failure signal and `exit` for success termination.

## Integration Points
Every PIC/non-PIC object in this directory includes this header; it is the ABI contract that keeps counters and cross-calls consistent.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
