# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/cmse-1c99.c

## Purpose
This file is an ARM CMSE regression/feature test that compiles direct CMSE intrinsic and attribute usage and checks that GCC emits the expected TrustZone-M security sequences for `cmse-1c99.c`.

## Important APIs/Data Structures
- Headers/templates pulled in by the file: `"cmse-1.c"`.
- CMSE-facing APIs and attributes are central when present: secure gateway entry attributes, nonsecure function pointer types, and ACLE helper intrinsics are what the backend lowering is really being validated against.

## Control Flow
- Control flow is intentionally minimal: the translation unit exists mainly to instantiate one backend pattern and then let DejaGnu inspect the generated assembly or dump output.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Backend behavior is pinned by options like `dg-options "-Os -mcmse -std=c99"`.
- Source-level dependencies are limited and explicit: `"cmse-1.c"`. The test relies on those headers/templates being available but does not define a wider subsystem dependency graph locally.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.
- For CMSE cases, the integration boundary also includes ARM ACLE secure-extension semantics and the special libgcc/helper entry points or assembler mnemonics that support secure gateways and nonsecure calls.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- CMSE tests carry extra risk because secure-entry prologues, register clearing, and nonsecure-call sequences are highly ABI-sensitive and can vary across feature combinations like softfp vs hard-sp.

## Test/Build Signals
- Primary build mode: `dg-do compile`.
- Key build knobs: `dg-options "-Os -mcmse -std=c99"`.
