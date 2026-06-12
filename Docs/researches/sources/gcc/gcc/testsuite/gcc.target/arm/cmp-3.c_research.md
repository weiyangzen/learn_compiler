# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmp-3.c

## Purpose
This file is a target-specific ARM code-generation regression test for `cmp-3.c`. It compiles a small focused snippet and uses assembly scans to lock in backend behavior.

## Important APIs/Data Structures
- Important local macros: `EQ`, `NE`, `LT`, `GT`, `LE`, `GE`, `TEST_EXPR`, `TEST`, `TEST_OP`. These usually generate repetitive intrinsic wrappers or large inline-asm payloads.
- Observed verification patterns include assembly/dump checks such as `\tbl\t`, `__aeabi`.

## Control Flow
- Conditional branches are part of the test shape, typically to encourage predication, condition-code output materialization, or secure-state filtering.
- Macro invocations such as `TEST_OP(eq, EQ)`, `TEST_OP(ne, NE)`, `TEST_OP(lt, LT)`, `TEST_OP(gt, GT)`, `TEST_OP(le, LE)`, `TEST_OP(ge, GE)`... expand into multiple related test functions without hand-writing each case.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_fp_dp_ok`, `dg-skip-if "need fp instructions" { *-*-*`.
- Backend behavior is pinned by options like `dg-options "-O"`, `dg-add-options arm_fp_dp`.
- Pass/fail ultimately depends on final scan directives, with 2 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-O"`, `dg-add-options arm_fp_dp`.
- The main success signals are textual scans for patterns like `\tbl\t`, `__aeabi`.
