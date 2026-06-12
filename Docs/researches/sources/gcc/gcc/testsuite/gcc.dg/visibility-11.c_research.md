# Research: sources/gcc/gcc/testsuite/gcc.dg/visibility-11.c

## Purpose
This file is a GCC symbol-visibility regression testcase under `gcc.dg` for `visibility-11.c`. Top-of-file intent notes include PR middle-end/20297, The memcpy FUNCTION_DECL built in the middle-end for block moves got hidden visibility from the first push, so the call didn't use the PLT.. DejaGnu treats it as compile { target i?86-*-* x86_64-*-*. Scenario-shaping options include -Os -fpic -mstringop-strategy=libcall. It focuses on ELF or Darwin visibility attributes and declarations, making sure GCC emits or suppresses hidden/default/exported symbols in the expected way. The visible callable surface is bar, foo.

## Important APIs/data structures
- Functions declared or defined: bar, foo.
- `extern` contracts: memcpy, bar.
- Struct types: a.
- File-scope objects or declaration anchors: a.
- Pragmas affecting semantics or vectorization: GCC.
- The important API surface is the declaration form itself: function or object visibility attributes, storage class, and any companion references that force emission.

## Control flow
Execution-relevant entrypoints are bar, foo. Visible statement structure includes 1 `return`. Most files keep runtime flow minimal because success is determined by emitted symbol attributes rather than behavior.

## Dependencies
Compiler-flag dependencies: -Os -fpic -mstringop-strategy=libcall. Target capability gates: fpic. These tests depend on object-format-specific visibility handling and any assembler or linker conventions the scan directives expect.

## Integration points
`dg-do` appears 1 time(s). `dg-options` appears 1 time(s). `dg-require-effective-target` appears 1 time(s). `dg-require-visibility` appears 1 time(s). `dg-skip-if` appears 1 time(s). `dg-final` appears 1 time(s). artifact scans look for memcpy@PLT. The path `sources/gcc/gcc/testsuite/gcc.dg/visibility-11.c` is consumed as one standalone testsuite translation unit..

## Risks
Target gating shows this testcase is architecture-, runtime-, or option-sensitive. Scan-based validation is brittle against harmless dump or assembler formatting churn. Visibility tests can break when symbol naming, section placement, or object-format policy shifts across targets.

## Test/build signals
Build/test signal summary: 26 source lines, 799 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-visibility` marker(s), 1 `dg-skip-if` marker(s), 1 `dg-final` marker(s), artifact scan coverage, symbol visibility coverage.
