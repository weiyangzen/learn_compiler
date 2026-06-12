# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-20.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-20.c`. Top-of-file intent notes include PR target/39175. DejaGnu treats it as compile. Scenario-shaping options include -O2 -fvisibility=hidden -fpic. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is foo, bar.

## Important APIs/data structures
- Functions declared or defined: foo, bar.
- GCC attributes used as part of the contract: noinline.
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are foo, bar. Visible statement structure includes 2 `return`. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Compiler-flag dependencies: -O2 -fvisibility=hidden -fpic. Attribute parsing and propagation matter via noinline. These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-require-visibility` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-20.c` is consumed as one standalone testsuite translation unit..

## Risks
Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 18 source lines, 266 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-visibility` marker(s), attribute coverage, symbol visibility coverage.
