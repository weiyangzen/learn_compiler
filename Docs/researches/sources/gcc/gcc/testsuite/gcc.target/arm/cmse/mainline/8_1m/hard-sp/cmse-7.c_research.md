# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/mainline/8_1m/hard-sp/cmse-7.c

## Purpose
This file is an ARM CMSE regression/feature test that compiles macro-instantiated secure/nonsecure entry code and checks that GCC emits the expected TrustZone-M security sequences for `cmse-7.c`.

## Important APIs/Data Structures
- Headers/templates pulled in by the file: `"../../../cmse-7.x"`.
- The shared `.x` include acts as a template API boundary: this file contributes target options and final scan expectations while the included body provides the reusable operation set.
- CMSE-facing APIs and attributes are central when present: secure gateway entry attributes, nonsecure function pointer types, and ACLE helper intrinsics are what the backend lowering is really being validated against.
- Observed verification patterns include assembly/dump checks such as `lsrs\t(r\[0-9\]|r10|fp|ip), \\1, #1.*blxns\t\\1`, `lsls\t(r\[0-9\]|r10|fp|ip), \\1, #1.*blxns\t\\1`, `push\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `vpush.64\t\{d8, d9, d10, d11, d12, d13, d14, d15\}`, `clrm\t\{(r0, )?(r1, )?(r2, )?(r3, )?(r4, )?(r5, )?(r6, )?(r7, )?(r8, )?(r9, )?(r10, )?(fp, )?(ip, )?APSR\}`, `clrm\t\{((r\[0-9\]|r10|fp|ip), ){12}APSR\}`....

## Control Flow
- A shared `.x` include supplies most of the executable statements; this file's local control flow is mostly the DejaGnu harness plus any ARM-only wrapper declarations and final scans.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Target gating depends on effective-target checks such as `dg-skip-if "Incompatible float ABI" { *-*-*`, `dg-skip-if "Skip these if testing double precision" {*-*-*`.
- Backend behavior is pinned by options like `dg-options "-mcmse -mfloat-abi=hard -mfpu=fpv5-sp-d16"`.
- Source-level dependencies are limited and explicit: `"../../../cmse-7.x"`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.
- Pass/fail ultimately depends on final scan directives, with 11 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.
- Because it includes a shared `.x` body, it also participates in GCC's template-style test reuse model, where multiple architectures wrap the same logical operation set with architecture-specific directives.
- For CMSE cases, the integration boundary also includes ARM ACLE secure-extension semantics and the special libgcc/helper entry points or assembler mnemonics that support secure gateways and nonsecure calls.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- When the executable body comes from a shared `.x` file, drift between the template and this wrapper's assumptions is a concrete maintenance risk because failures may look target-specific even when the root cause is shared.
- CMSE tests carry extra risk because secure-entry prologues, register clearing, and nonsecure-call sequences are highly ABI-sensitive and can vary across feature combinations like softfp vs hard-sp.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-mcmse -mfloat-abi=hard -mfpu=fpv5-sp-d16"`.
- The main success signals are textual scans for patterns like `lsrs\t(r\[0-9\]|r10|fp|ip), \\1, #1.*blxns\t\\1`, `lsls\t(r\[0-9\]|r10|fp|ip), \\1, #1.*blxns\t\\1`, `push\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `vpush.64\t\{d8, d9, d10, d11, d12, d13, d14, d15\}`, `clrm\t\{(r0, )?(r1, )?(r2, )?(r3, )?(r4, )?(r5, )?(r6, )?(r7, )?(r8, )?(r9, )?(r10, )?(fp, )?(ip, )?APSR\}`, `clrm\t\{((r\[0-9\]|r10|fp|ip), ){12}APSR\}`, `clrm\t\{\[^\}\]\+(r\[0-9\]|r10|fp|ip),\[^\}\]\+\}.*blxns\t\\1`, `vscclrm\t\{s0-s31, VPR\}`....
