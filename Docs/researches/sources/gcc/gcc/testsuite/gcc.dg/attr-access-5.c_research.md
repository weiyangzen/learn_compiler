# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-5.c

## Purpose
This compile-and-dump test ensures that both declaration attributes and the function signature survive into GIMPLE pretty-printing. It is not validating diagnostics; it is validating internal attribute retention.

## Important APIs/Data Structures
- `One function `f` combining `aligned (32)` and `access (write_only, 2, 1)` attributes.`
- ``__builtin_memset` inside the function body.`
- `Three `dg-final` GIMPLE scans that look for the aligned attribute, the access attribute, and the rendered signature.`

## Control Flow
The compiler lowers the single function to GIMPLE, then the harness scans the dump for textual evidence that `aligned`, `access`, and the full function type are all still attached to the declaration.

## Dependencies
Important harness options: `dg-options "-fdump-tree-gimple" `.

## Integration Points
The file tests attribute propagation from parsing through GIMPLE dumping, which matters for later optimization and diagnostic passes that consume attribute metadata. The opening source comment frames the testcase as: { dg-do compile } { dg-options "-fdump-tree-gimple" }.

## Risks
Pretty-printer output is intentionally part of the oracle, so formatting changes can require updates. The semantic content, however, is high-value because lost attributes can affect downstream analyses.

## Test/Build Signals
The primary harness mode is `dg-do compile `. It also uses 3 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output.
