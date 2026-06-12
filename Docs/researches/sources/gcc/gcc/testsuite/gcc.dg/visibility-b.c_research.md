# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-b.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-b.c`. DejaGnu treats it as assemble { target *-*-darwin*. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is mach_error_type.

## Important APIs/data structures
- Functions declared or defined: mach_error_type.
- `extern` contracts: __attribute__.
- Macro constants or helpers: __private_extern__.
- File-scope objects or declaration anchors: n.
- GCC attributes used as part of the contract: visibility ("hidden".
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are mach_error_type. Visible statement structure includes 1 `if`, 2 `return`. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Attribute parsing and propagation matter via visibility ("hidden". These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-b.c` is consumed as one standalone testsuite translation unit..

## Risks
Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 13 source lines, 224 bytes, 1 `dg-do` marker(s), attribute coverage, symbol visibility coverage.
