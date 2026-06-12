# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cpunative/native_cpu_22.c

## Purpose
This file is a native CPU detection test in GCC's AArch64 testsuite. It drives a `compile { target { { aarch64*-*-linux*` test with additional options "-mcpu=native"; compiler environment overrides GCC_CPUINFO=$srcdir/gcc.target/aarch64/cpunative/info_22. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=1.

## Dependencies
Harness-set environment: GCC_CPUINFO -> $srcdir/gcc.target/aarch64/cpunative/info_22 DejaGNU directives used: additional-options, do, final, set-compiler-env-var

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Native-CPU tests depend on harness configuration and sanitized procinfo input, so portability across hosts is intentionally constrained.

## Test/Build Signals
`dg-do`: compile { target { { aarch64*-*-linux* `dg-additional-options`: "-mcpu=native" `dg-final` checks include scan-assembler {\.arch armv8-a\+flagm2\+lse\+dotprod\+rdma\+crc\+fp16fml\+jscvt\+rcpc2\+frintts\+i8mm\+bf16\+sve2-aes\+sve2-bitperm\+sve2-sha3\+sve2-sm4\+sb\+ssbs\+pauth\n. Environment shaping: GCC_CPUINFO=$srcdir/gcc.target/aarch64/cpunative/info_22.
