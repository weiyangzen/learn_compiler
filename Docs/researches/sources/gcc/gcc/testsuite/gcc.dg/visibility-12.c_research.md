# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-12.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-12.c`. Top-of-file intent notes include Test that dllimport'd functions have default visibility.. Scenario-shaping options include -fvisibility=hidden. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is f1, f2.

## Important APIs/data structures
- Functions declared or defined: f1, f2.
- `extern` contracts: __attribute__.
- GCC attributes used as part of the contract: dllimport.
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are f1, f2. Statement-level control flow is intentionally shallow. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Compiler-flag dependencies: -fvisibility=hidden. Attribute parsing and propagation matter via dllimport. These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-options` appears 1 time(s). `dg-require-visibility` appears 1 time(s). `dg-final` appears 1 time(s). artifact scans look for f1. The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-12.c` is consumed as one standalone testsuite translation unit..

## Risks
Scan-based validation is brittle against harmless dump or assembler formatting churn. Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 10 source lines, 283 bytes, 1 `dg-options` marker(s), 1 `dg-require-visibility` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, symbol visibility coverage.
