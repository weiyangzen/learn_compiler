# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alias-5.c

## Purpose
This compile-only diagnostic test verifies how GCC handles alias targets spelled with extended identifier characters or invalid bytes. It ensures the compiler diagnoses the resulting undefined symbol names consistently in an ASCII locale.

## Important APIs/Data Structures
- `Six alias declarations whose target strings contain non-ASCII bytes or universal-character escapes.`
- ``dg-require-ascii-locale` ensures the diagnostics are predictable.`
- `Each declaration is annotated with the exact undefined-symbol spelling GCC should diagnose.`

## Control Flow
The file emits six declarations with progressively stranger alias strings, from raw byte escapes to large Unicode escapes. The testcase passes only if GCC reports the exact undefined symbol form expected for each spelling.

## Dependencies
Target/runtime gating comes from `dg-require-alias "" `, `dg-require-ascii-locale "" `. Important harness options: `dg-options "-std=gnu99 -w" `.

## Integration Points
It exercises alias parsing, string/identifier normalization, and diagnostic rendering for symbol names. The opening source comment frames the testcase as: Verify diagnostics for aliases to strings containing extended identifiers or bad characters..

## Risks
Character-set handling is notoriously platform-sensitive, which is why the file constrains locale and skips AIX. Diagnostic spelling changes can require careful testcase updates.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 6 expected error annotation(s). The test has conditional expected-failure or skip logic for known target limitations, which is part of its stability contract.
