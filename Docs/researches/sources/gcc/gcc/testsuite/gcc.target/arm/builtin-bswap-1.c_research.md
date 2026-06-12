# Research: sources/gcc/gcc/testsuite/gcc.target/arm/builtin-bswap-1.c

## Purpose
This file validates builtin lowering for `builtin-bswap-1.c` by compiling small wrappers or shared templates and scanning the resulting ARM assembly for the canonical instruction sequence.

## Important APIs/Data Structures
- Headers/templates pulled in by the file: `"builtin-bswap.x"`.
- The shared `.x` include acts as a template API boundary: this file contributes target options and final scan expectations while the included body provides the reusable operation set.
- Observed verification patterns include assembly/dump checks such as `orr\[ \t\]`, `revsh\\t`, `revshne\\t`, `rev16\\t`, `rev16ne\\t`, `rev\\t`....

## Control Flow
- A shared `.x` include supplies most of the executable statements; this file's local control flow is mostly the DejaGnu harness plus any ARM-only wrapper declarations and final scans.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-require-effective-target arm_arch_v6t2_ok`.
- Backend behavior is pinned by options like `dg-add-options arm_arch_v6t2`, `dg-additional-options "-O2 -mtune=cortex-a53"`.
- Source-level dependencies are limited and explicit: `"builtin-bswap.x"`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 7 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.
- Because it includes a shared `.x` body, it also participates in GCC's template-style test reuse model, where multiple architectures wrap the same logical operation set with architecture-specific directives.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- When the executable body comes from a shared `.x` file, drift between the template and this wrapper's assumptions is a concrete maintenance risk because failures may look target-specific even when the root cause is shared.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-add-options arm_arch_v6t2`, `dg-additional-options "-O2 -mtune=cortex-a53"`.
- The main success signals are textual scans for patterns like `orr\[ \t\]`, `revsh\\t`, `revshne\\t`, `rev16\\t`, `rev16ne\\t`, `rev\\t`, `revne\\t`.
