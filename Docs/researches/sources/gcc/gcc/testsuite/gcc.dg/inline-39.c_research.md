# Research: sources/gcc/gcc/testsuite/gcc.dg/inline-39.c

## Purpose
This file is a GCC testsuite inlining regression case for `inline-39.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on preserving a narrow historical compiler behavior encoded through directives, generated dumps, and sometimes runtime checks. The visible code surface centers on bar, foo, foo2. Scenario shaping options include -O2 -fdump-tree-optimized -fdisable-tree-einline=foo2 -fdisable-ipa-inline -Wno-attributes.

## Important APIs/data structures
- Functions declared or defined in the testcase: bar, foo, foo2.
- File-scope objects or declaration anchors: g.
- GCC attributes under test: always_inline.

## Control flow
Execution and optimization pressure flow through bar, foo, foo2. Visible statement structure includes 2 `return`. Post-compile validation is driven by pattern checks such as bar.

## Dependencies
Attribute parsing and propagation matter via always_inline. Compiler-pass dependencies are explicitly selected by options such as -O2 -fdump-tree-optimized -fdisable-tree-einline=foo2 -fdisable-ipa-inline -Wno-attributes. These inline-focused cases depend on the front end, middle end, and assembler output each preserving the expected inline emission semantics.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-tree-optimized -fdisable-tree-einline=foo2 -fdisable-ipa-inline -Wno-attributes. `dg-add-options` contributes bind_pic_locally. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as bar. The path `sources/gcc/gcc/testsuite/gcc.dg/inline-39.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. Inline cases are sensitive to language-mode semantics, emission rules, and target-specific code generation details.

## Test/build signals
Build/test signal summary: 22 source lines, 398 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, inline semantics coverage.
