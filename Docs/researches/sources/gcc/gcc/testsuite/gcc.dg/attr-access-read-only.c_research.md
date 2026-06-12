# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-read-only.c

## Purpose
This compile-only validation suite exercises the syntax and operand rules for `access(read_only, ...)`. It is effectively a specification test for how GCC parses and type-checks the attribute.

## Important APIs/Data Structures
- `Macros `rdonly` and `RDONLY(...)` for `access(read_only, ...)`.`
- `A large set of declarations covering missing arguments, bad modes, non-pointer operands, bad size-index operands, constness, function pointers, pointer-to-function variables, and typedefs.`
- `Expected diagnostics include both hard errors and explanatory notes.`

## Control Flow
The file starts with malformed spellings and missing-argument cases, then moves through a matrix of declarations whose positional operands intentionally reference the wrong argument kinds or values. It finishes with accepted forms on pointers-to-functions and typedefs to prove the valid path remains open.

## Dependencies
Important harness options: `dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" `.

## Integration Points
The testcase feeds directly into GCC's attribute parsing, declaration merging, and parameter-type validation logic, and it also touches macro expansion tracking through its `dg-*` caret notes. The opening source comment frames the testcase as: PR middle-end/83859 - attribute to establish relation between parameters for buffer and its size Test to verify the handling of attribute access (read_only) syntax. { dg-do compile } { dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" }.

## Risks
Because many cases are diagnostic-only, this file is sensitive to wording changes. It is also easy for one validation rule to mask another during parser recovery.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 18 expected error annotation(s), 1 expected warning annotation(s).
