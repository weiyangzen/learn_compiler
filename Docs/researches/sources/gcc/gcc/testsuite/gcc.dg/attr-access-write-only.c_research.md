# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-write-only.c

## Purpose
This compile-only validation suite covers the syntax and semantic rules of `access(write_only, ...)`. It is the write-only counterpart to the read-only and read-write attribute tests.

## Important APIs/Data Structures
- `Macro `WRONLY(...)` for `access(write_only, ...)`.`
- `Negative tests for spelling, arity, bad pointer positions, const-qualified pointers, invalid size operands, and function-pointer operands.`
- `Accepted declarations for pointers-to-functions and typedefs where the attribute is semantically valid.`

## Control Flow
The file first forces generic parsing and missing-argument errors, then uses a matrix of intentionally bad declarations to verify that GCC rejects non-pointer positions, const-qualified write-only targets, invalid index values, and function-type operands. The later declarations demonstrate accepted pointer-to-function and typedef forms.

## Dependencies
Important harness options: `dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" `.

## Integration Points
It exercises the same attribute parsing and validation machinery as the other access-mode tests, but with write-only-specific qualifier rules. The opening source comment frames the testcase as: PR middle-end/83859 - attribute to establish relation between parameters for buffer and its size Test to verify the handling of attribute access (write_only) syntax. { dg-do compile } { dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" }.

## Risks
Write-only semantics are prone to false positives around const qualification and operand indexing. Like the sibling files, this testcase is message-sensitive.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 19 expected error annotation(s), 1 expected warning annotation(s).
