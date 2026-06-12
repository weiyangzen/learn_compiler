# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr108475-haproxy-tcpcheck.c

## Purpose
Reduced from haproxy-2.7.1: src/tcpcheck.c. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `isttest`, `proxy_parse_httpchk_req`
- Named structs/types in play: `struct list`, `struct buffer`, `struct proxy`, `struct ist`, `struct http_meth`, `struct tcpcheck_http_hdr`, ...

## Control flow
- `isttest` (lines 36-36): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `proxy_parse_httpchk_req` (lines 102-107): is intentionally small and mostly checks that this construct compiles under the analyzer.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Forces `-fno-exceptions`, usually to avoid target-specific EH interactions in analyzer paths

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Harness directives: `{ dg-additional-options "-Wno-analyzer-too-complex" }`; `{ dg-additional-options "-fno-exceptions" }`
- Forbidden diagnostics: `check of 'meth' for NULL after already dereferencing it`, `check of 'vsn' for NULL after already dereferencing it`
