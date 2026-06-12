# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-graphs.c

## Purpose
- Minimal trigger program for graph-bearing diagnostics in plain text.
- Keeps program logic trivial so all interesting structure comes from the plugin rather than from the source file.

## Important APIs/Data Structures
- The key trigger is the call to `here()`, which the plugin recognizes to attach graph metadata to a synthetic diagnostic.
- Testsuite directives select formatter behavior such as HTML export or SARIF file generation.

## Control Flow
- Compilation reaches `here()`, the plugin emits one placeholder error with attached graphs, and GCC serializes those graphs in the selected output format.
- Formatted variants hand off to a Python validator; the plain-text variant relies only on the direct error expectation.

## Dependencies
- Depends on `diagnostic_plugin_test_graphs.cc` for graph construction and on GCC diagnostic graph serialization.
- The HTML case also requires `dg-require-dot`; the SARIF case relies on SARIF helper hooks such as `verify-sarif-file`.

## Integration Points
- Producer-side companion is `diagnostic_plugin_test_graphs.cc`, which emits the fixed message `this is a placeholder error, with graphs`.
- All checks stay inside the DejaGnu directives embedded in the C file.

## Risks
- Graph ids, labels, and ordering are serialized data, so output-format refactors can fail the test without changing the abstract graph semantics.
- The harness assumes exactly one trigger and one emitted diagnostic.

## Test/Build Signals
- The core expected error text is `this is a placeholder error, with graphs`.
- No external validator runs for this variant.
