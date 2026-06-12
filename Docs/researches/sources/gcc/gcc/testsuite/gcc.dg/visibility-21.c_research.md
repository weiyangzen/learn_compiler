# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-21.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-21.c`. Top-of-file intent notes include Test visibility attribute on function definition.. DejaGnu treats it as compile. Scenario-shaping options include -O2 -fsection-anchors. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is f_weak_hidden.

## Important APIs/data structures
- Functions declared or defined: f_weak_hidden.
- GCC attributes used as part of the contract: weak, visibility("hidden".
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are f_weak_hidden. Visible statement structure includes 1 `return`. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Compiler-flag dependencies: -O2 -fsection-anchors. Target capability gates: section_anchors. Attribute parsing and propagation matter via weak, visibility("hidden". These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-require-effective-target` appears 1 time(s). `dg-require-visibility` appears 1 time(s). `dg-final` appears 1 time(s). artifact scans look for ANCHOR. The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-21.c` is consumed as one standalone testsuite translation unit..

## Risks
Target gating shows this testcase is architecture-, runtime-, or option-sensitive. Scan-based validation is brittle against harmless dump or assembler formatting churn. Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 14 source lines, 408 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-visibility` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, symbol visibility coverage.
