# Research: sources/gcc/gcc/testsuite/gcc.target/i386/invsize-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/invsize-3.c` is a diagnostic regression for invsize 3 where the primary contract is compiler error or warning behavior rather than runtime execution.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `""`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Diagnostic-oriented cases also couple to frontend parsing and diagnostic formatting.

## Risks
Diagnostic cases are sensitive to wording, source locations, and optimization-dependent parser paths.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `""`.
- Expected warnings: `"unsupported size"`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
