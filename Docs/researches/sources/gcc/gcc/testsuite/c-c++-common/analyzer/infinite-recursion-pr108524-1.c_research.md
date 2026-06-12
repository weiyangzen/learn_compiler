# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-pr108524-1.c

## Purpose
Reduced from qemu-7.2.0's qobject/json-parser.c, which is licensed under LGPLv2.1 or later. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `parse_array`, `parse_value`
- Named structs/types in play: `struct _GQueue`, `struct Error`, `struct QList`, `struct QObject`, `struct QObjectBase_`, `struct QTailQLink`, ...
- Externally modeled APIs/calls: `parser_context_pop_token`, `qlist_new`, `parser_context_peek_token`, `qlist_append_obj`, `QOBJECT`, `qobject_unref`, `parse_keyword`

## Control flow
- `parse_array` (lines 73-127): calls local helpers `parse_value`; uses `goto`-based cleanup; contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `parse_value` (lines 131-147): calls local helpers `parse_array`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-call-summaries -Wno-analyzer-too-complex" }`
- Forbidden diagnostics: `infinite recursion`
