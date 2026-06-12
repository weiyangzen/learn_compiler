# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/build-attributes/build-attribute-define-nok.c

## Purpose
This file is a ELF build-attributes emission test in GCC's AArch64 testsuite. It drives a `compile { target { aarch64*-*-linux* && { ! aarch64_gas_has_build_attributes` test.

## Important APIs/Data Structures
The file keeps its API surface intentionally minimal; the important interface is the dg harness contract expressed in comments and command-line options.

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=1, for=1.

## Dependencies
DejaGNU directives used: do

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The main risk is overfitting to a single code-generation pattern when multiple equivalent encodings could be acceptable on future backends.

## Test/Build Signals
`dg-do`: compile { target { aarch64*-*-linux* && { ! aarch64_gas_has_build_attributes
