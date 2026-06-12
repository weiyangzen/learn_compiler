# Research: sources/gcc/gcc/testsuite/gcc.target/arm/bti-2.c

## Purpose
This file is a target-specific ARM code-generation regression test for `bti-2.c`. It compiles a small focused snippet and uses assembly scans to lock in backend behavior.

## Important APIs/Data Structures
- Function entry points under test: `f_jump_table`, `f_label_address`.
- Observed verification patterns include assembly/dump checks such as `\tbti`.

## Control Flow
- Top-level functions defined here: `f_jump_table`, `f_label_address`.
- The test drives backend selection through one or more `switch` statements so jump-table layout and branch form can be inspected in assembly.
- A counted loop is present, usually to trigger vectorization or repeated scalar lowering under the selected target attributes.
- The source includes an explicit `goto`, which is useful for locking in a backward-branch or label-addressing code path.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_arch_v8_1m_main_ok`.
- Backend behavior is pinned by options like `dg-options "-Os"`, `dg-add-options arm_arch_v8_1m_main`, `dg-additional-options "-mfloat-abi=softfp -mbranch-protection=bti --save-temps"`.
- Pass/fail ultimately depends on final scan directives, with 1 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-Os"`, `dg-add-options arm_arch_v8_1m_main`, `dg-additional-options "-mfloat-abi=softfp -mbranch-protection=bti --save-temps"`.
- The main success signals are textual scans for patterns like `\tbti`.
