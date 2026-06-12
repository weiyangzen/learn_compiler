# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/bitfield-1.c

## Purpose
This file is an ARM CMSE regression/feature test that compiles direct CMSE intrinsic and attribute usage and checks that GCC emits the expected TrustZone-M security sequences for `bitfield-1.c`.

## Important APIs/Data Structures
- Function entry points under test: `__attribute__`, `main`.
- CMSE-facing APIs and attributes are central when present: secure gateway entry attributes, nonsecure function pointer types, and ACLE helper intrinsics are what the backend lowering is really being validated against.
- Observed verification patterns include assembly/dump checks such as `vstr\tFPCXTNS, \\\[sp, #-4\\\]!`, `movw\tr1, #1855`, `movt\tr1, 65535`, `ands\tr0(, r0)?, r1`, `vscclrm\t\{s0-s15, VPR\}`, `clrm\t\{r1, r2, r3, ip, APSR\}`....

## Control Flow
- Top-level functions defined here: `__attribute__`, `main`.
- Conditional branches are part of the test shape, typically to encourage predication, condition-code output materialization, or secure-state filtering.

## Dependencies
- Backend behavior is pinned by options like `dg-options "--save-temps -mcmse -Wl,--section-start,.gnu.sgstubs=[cmse_sgstubs]"`.
- Pass/fail ultimately depends on final scan directives, with 8 `dg-final` assertion(s) anchoring expected assembly or dump text.

## Integration Points
- The file integrates with GCC's DejaGnu testsuite rather than with production runtime code; its observable output is compiler diagnostics, assembly text, or RTL dump content.
- Its main downstream integration point is the ARM backend: instruction selection, attribute handling, calling convention details, and feature gating all surface through this test.
- For CMSE cases, the integration boundary also includes ARM ACLE secure-extension semantics and the special libgcc/helper entry points or assembler mnemonics that support secure gateways and nonsecure calls.

## Risks
- Assembly-pattern tests are brittle by design: harmless mnemonic spelling changes, different register allocation, or alternative but equivalent lowering can break the scan without a real semantic regression.
- Optimization level is part of the contract. Any backend or middle-end change that alters if-conversion, vectorization, inlining, or scheduling can invalidate expected output.
- CMSE tests carry extra risk because secure-entry prologues, register clearing, and nonsecure-call sequences are highly ABI-sensitive and can vary across feature combinations like softfp vs hard-sp.

## Test/Build Signals
- Key build knobs: `dg-options "--save-temps -mcmse -Wl,--section-start,.gnu.sgstubs=[cmse_sgstubs]"`.
- The main success signals are textual scans for patterns like `vstr\tFPCXTNS, \\\[sp, #-4\\\]!`, `movw\tr1, #1855`, `movt\tr1, 65535`, `ands\tr0(, r0)?, r1`, `vscclrm\t\{s0-s15, VPR\}`, `clrm\t\{r1, r2, r3, ip, APSR\}`, `vldr\tFPCXTNS, \\\[sp\\\], #4`, `bxns`.
