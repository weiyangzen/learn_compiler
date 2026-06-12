# Research: sources/gcc/gcc/testsuite/gcc.target/arm/attr-neon.c

## Purpose
This file verifies that per-function or per-translation-unit ARM target attributes in `attr-neon.c` are accepted and influence backend code generation as intended.

## Important APIs/Data Structures
- Function entry points under test: `__attribute__`.
- Function `target(...)` attributes are the important API surface here: the file checks that attribute parsing and backend option switching stay synchronized.
- Observed verification patterns include assembly/dump checks such as `\.fpu\\s+vfp\n`, `\.fpu\\s+neon\n`, `vshl`.

## Control Flow
- Top-level functions defined here: `__attribute__`.
- A counted loop is present, usually to trigger vectorization or repeated scalar lowering under the selected target attributes.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_neon_ok`.
- Backend behavior is pinned by options like `dg-options "-O2 -ftree-vectorize"`, `dg-add-options arm_neon arm_v8_vfp`.
- Pass/fail ultimately depends on final scan directives, with 3 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- Attribute tests can fail either because parsing rejected an option, because option merging changed, or because the backend accepted the attribute but selected the wrong instruction set state.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-O2 -ftree-vectorize"`, `dg-add-options arm_neon arm_v8_vfp`.
- The main success signals are textual scans for patterns like `\.fpu\\s+vfp\n`, `\.fpu\\s+neon\n`, `vshl`.
