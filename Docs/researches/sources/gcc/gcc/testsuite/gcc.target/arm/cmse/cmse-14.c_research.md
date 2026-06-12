# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/cmse-14.c

## Purpose
This file is an ARM CMSE regression/feature test that compiles direct CMSE intrinsic and attribute usage and checks that GCC emits the expected TrustZone-M security sequences for `cmse-14.c`.

## Important APIs/Data Structures
- Function entry points under test: `foo`.
- CMSE-facing APIs and attributes are central when present: secure gateway entry attributes, nonsecure function pointer types, and ACLE helper intrinsics are what the backend lowering is really being validated against.
- Observed verification patterns include assembly/dump checks such as `push\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `clrm\t\{(r0, )?(r1, )?(r2, )?(r3, )?(r4, )?(r5, )?(r6, )?(r7, )?(r8, )?(r9, )?(r10, )?(fp, )?(ip, )?APSR\}`, `clrm\t\{((r\[0-9\]|r10|fp|ip), ){12}APSR\}`, `clrm\t\{\[^\}\]\+(r\[0-9\]|r10|fp|ip),\[^\}\]\+\}.*blxns\t\\1`, `pop\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `bl\t__gnu_cmse_nonsecure_call`....

## Control Flow
- Top-level functions defined here: `foo`.

## Dependencies
- Harness action: `dg-do compile`. This determines whether DejaGnu compiles, assembles, or otherwise processes the file.
- Backend behavior is pinned by options like `dg-options "-mcmse"`.
- Pass/fail ultimately depends on final scan directives, with 9 `dg-final` assertion(s) anchoring expected assembly or dump text.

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
- Key build knobs: `dg-options "-mcmse"`.
- The main success signals are textual scans for patterns like `push\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `clrm\t\{(r0, )?(r1, )?(r2, )?(r3, )?(r4, )?(r5, )?(r6, )?(r7, )?(r8, )?(r9, )?(r10, )?(fp, )?(ip, )?APSR\}`, `clrm\t\{((r\[0-9\]|r10|fp|ip), ){12}APSR\}`, `clrm\t\{\[^\}\]\+(r\[0-9\]|r10|fp|ip),\[^\}\]\+\}.*blxns\t\\1`, `pop\t\{r4, r5, r6, r7, r8, r9, r10, fp\}`, `bl\t__gnu_cmse_nonsecure_call`, `^(.*\\s)?bl?\[^\\s]*\\s+bar`, `blxns`....
