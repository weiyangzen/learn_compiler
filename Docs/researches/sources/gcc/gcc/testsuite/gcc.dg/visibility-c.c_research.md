# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-c.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-c.c`. Top-of-file intent notes include Test that visibility works on common symbols also.. DejaGnu treats it as assemble. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is f.

## Important APIs/data structures
- Functions declared or defined: f.
- GCC attributes used as part of the contract: __visibility__("hidden".
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are f. Statement-level control flow is intentionally shallow. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Attribute parsing and propagation matter via __visibility__("hidden". These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). `dg-require-visibility` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-c.c` is consumed as one standalone testsuite translation unit..

## Risks
Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 10 source lines, 207 bytes, 1 `dg-do` marker(s), 1 `dg-require-visibility` marker(s), attribute coverage, symbol visibility coverage.
