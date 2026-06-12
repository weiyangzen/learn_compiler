# Research: sources/gcc/gcc/testsuite/gcc.target/arm/attr-crypto.c

## Purpose
This file verifies that per-function or per-translation-unit ARM target attributes in `attr-crypto.c` are accepted and influence backend code generation as intended.

## Important APIs/Data Structures
- Function entry points under test: `target`.
- Headers/templates pulled in by the file: `"arm_neon.h"`.
- Function `target(...)` attributes are the important API surface here: the file checks that attribute parsing and backend option switching stay synchronized.
- Observed verification patterns include assembly/dump checks such as `sha256su0.32\tq\[0-9\]+, q\[0-9\]+`.

## Control Flow
- Top-level functions defined here: `target`.
- The test drives backend selection through one or more `switch` statements so jump-table layout and branch form can be inspected in assembly.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-skip-if "-mpure-code supports M-profile only" { *-*-*`, `dg-require-effective-target arm_fp_ok`.
- Backend behavior is pinned by options like `dg-options "-O2 -march=armv8-a+simd"`, `dg-add-options arm_fp`.
- Source-level dependencies are limited and explicit: `"arm_neon.h"`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 1 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- Attribute tests can fail either because parsing rejected an option, because option merging changed, or because the backend accepted the attribute but selected the wrong instruction set state.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-O2 -march=armv8-a+simd"`, `dg-add-options arm_fp`.
- The main success signals are textual scans for patterns like `sha256su0.32\tq\[0-9\]+, q\[0-9\]+`.
