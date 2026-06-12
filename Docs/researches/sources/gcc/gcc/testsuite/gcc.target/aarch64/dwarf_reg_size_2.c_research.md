# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/dwarf_reg_size_2.c

## Purpose
This file is a DWARF debug-info emission test in GCC's AArch64 testsuite. It drives a `run { target aarch64_sve_hw` test with compiler options "-fbuilding-libgcc".

## Important APIs/Data Structures
Pragmas: GCC target "+sve"

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
Direct includes: dwarf_reg_size_1.c DejaGNU directives used: do, options

## Integration Points
It directly composes with sibling helper files sources/gcc/gcc/testsuite/gcc.target/aarch64/dwarf_reg_size_1.c.

## Risks
The main risk is overfitting to a single code-generation pattern when multiple equivalent encodings could be acceptable on future backends.

## Test/Build Signals
`dg-do`: run { target aarch64_sve_hw `dg-options`: "-fbuilding-libgcc"
