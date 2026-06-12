# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-6.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-6.c`. Top-of-file intent notes include Test visibility attribute on definition of global variable that has already had a forward declaration.. DejaGnu treats it as compile. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way.

## Important APIs/data structures
- `extern` contracts: xyzzy.
- File-scope objects or declaration anchors: xyzzy.
- GCC attributes used as part of the contract: visibility ("hidden".
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Statement-level control flow is intentionally shallow. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Attribute parsing and propagation matter via visibility ("hidden". These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). `dg-require-visibility` appears 1 time(s). `dg-final` appears 1 time(s). artifact scans look for xyzzy. The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-6.c` is consumed as one standalone testsuite translation unit..

## Risks
Scan-based validation is brittle against harmless dump or assembler formatting churn. Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 11 source lines, 290 bytes, 1 `dg-do` marker(s), 1 `dg-require-visibility` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, symbol visibility coverage.
