# Research: sources/gcc/gcc/testsuite/gcc.target/arm/attr-neon-builtin-fail.c

## Purpose
This file verifies that per-function or per-translation-unit ARM target attributes in `attr-neon-builtin-fail.c` are accepted and influence backend code generation as intended.

## Important APIs/Data Structures
- Function entry points under test: `__attribute__`.
- Headers/templates pulled in by the file: `<arm_neon.h>`.
- Function `target(...)` attributes are the important API surface here: the file checks that attribute parsing and backend option switching stay synchronized.

## Control Flow
- Top-level functions defined here: `__attribute__`.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_neon_h_ok`.
- Backend behavior is pinned by options like `dg-options "-O2"`, `dg-add-options arm_neon_h`.
- Source-level dependencies are limited and explicit: `<arm_neon.h>`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- Attribute tests can fail either because parsing rejected an option, because option merging changed, or because the backend accepted the attribute but selected the wrong instruction set state.
- Diagnostic wording is another risk surface here: negative tests can become flaky if GCC changes the exact emitted message or the phase that reports it.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-O2"`, `dg-add-options arm_neon_h`.
- With few or no explicit scan patterns, the build signal is mostly successful compilation/assembly of the declared test functions under the requested target feature set.
