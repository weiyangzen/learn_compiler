# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/build-attributes/build-attribute-standard.c

## Purpose
This file is a ELF build-attributes emission test in GCC's AArch64 testsuite. It drives a `compile { target { aarch64*-*-linux* && aarch64_gas_has_build_attributes` test with compiler options "-mbranch-protection=standard -dA". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=1.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: compile { target { aarch64*-*-linux* && aarch64_gas_has_build_attributes `dg-options`: "-mbranch-protection=standard -dA" `dg-final` checks include scan-assembler "\.aeabi_subsection aeabi_feature_and_bits, optional, ULEB128", scan-assembler "\.aeabi_attribute Tag_Feature_BTI, 1\t\/\/ Tag_Feature_BTI: true", scan-assembler "\.aeabi_attribute Tag_Feature_PAC, 1\t\/\/ Tag_Feature_PAC: true", scan-assembler "\.aeabi_attribute Tag_Feature_GCS, 1\t\/\/ Tag_Feature_GCS: true", and 1 more.
