# Research: sources/gcc/gcc/testsuite/gcc.target/arm/attr_thumb-static.c

## Purpose
This file verifies that per-function or per-translation-unit ARM target attributes in `attr_thumb-static.c` are accepted and influence backend code generation as intended.

## Important APIs/Data Structures
- Function entry points under test: `__attribute__`, `main`.
- Function `target(...)` attributes are the important API surface here: the file checks that attribute parsing and backend option switching stay synchronized.

## Control Flow
- Top-level functions defined here: `__attribute__`, `main`.

## Dependencies
- Harness action: `dg-do run`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- Attribute tests can fail either because parsing rejected an option, because option merging changed, or because the backend accepted the attribute but selected the wrong instruction set state.

## Test/Build Signals
- Primary build mode: `dg-do run`.
- With few or no explicit scan patterns, the build signal is mostly successful compilation/assembly of the declared test functions under the requested target feature set.
