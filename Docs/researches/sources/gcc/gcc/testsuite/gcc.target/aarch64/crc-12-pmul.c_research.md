# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/crc-12-pmul.c

## Purpose
This file is a CRC recognition/code-generation test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-march=armv8-a+crypto -O2 -fdump-rtl-dfinish -fdump-tree-crc -fdisable-tree-phiopt2 -fdisable-tree-phiopt3". Its success criterion is tied to tree-dump patterns, RTL-dump patterns rather than program output.

## Important APIs/Data Structures
The file keeps its API surface intentionally minimal; the important interface is the dg harness contract expressed in comments and command-line options.

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=1.

## Dependencies
Direct includes: ../../gcc.dg/torture/crc-12.c DejaGNU directives used: do, final, options, skip-if

## Integration Points
The file integrates with the testsuite validation layer through GIMPLE/tree dumps, RTL combine dumps.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-march=armv8-a+crypto -O2 -fdump-rtl-dfinish -fdump-tree-crc -fdisable-tree-phiopt2 -fdisable-tree-phiopt3" `dg-final` checks include scan-tree-dump "calculates CRC!" "crc", scan-tree-dump-times "Couldn't generate faster CRC code." 0 "crc", scan-rtl-dump "pmull" "dfinish". `dg-skip-if` expectations are present.
