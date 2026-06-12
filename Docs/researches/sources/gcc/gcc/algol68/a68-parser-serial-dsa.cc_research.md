# Research: sources/gcc/gcc/algol68/a68-parser-serial-dsa.cc

## Purpose

`a68-parser-serial-dsa.cc` is a small post-parse analysis pass that marks serial clauses whose elaboration may perform dynamic stack allocation. It does not transform code; it annotates `SERIAL_CLAUSE` nodes with a boolean flag that later phases can consult.

## Important APIs and Data Structures

The exported entry point is `a68_serial_dsa(NODE_T *p)`.

The file's only internal helper is:

- `serial_dsa_check_serial_clause(NODE_T *p, bool *dsa)`.

Key data and annotations are:

- parse nodes of kind `SERIAL_CLAUSE`, `GENERATOR`, and `DEFINING_IDENTIFIER`,
- `DYNAMIC_STACK_ALLOCS(p)`, the flag written on serial-clause nodes,
- `MOID(p)` and `TAX(p)` metadata used to determine whether a declaration denotes a ref to rows allocated outside the heap.

An optional `SERIAL_DSA_DEBUG` macro enables stderr tracing.

## Control Flow

`a68_serial_dsa` recursively traverses the whole parse tree. For every `SERIAL_CLAUSE` node it:

1. initializes `dsa = false`,
2. calls `serial_dsa_check_serial_clause` on the clause body,
3. stores the result in `DYNAMIC_STACK_ALLOCS(p)`.

`serial_dsa_check_serial_clause` walks the clause body until it can prove dynamic stack allocation is possible. It marks a clause as DSA-producing in two situations:

- a `GENERATOR` whose subnode is `LOC_SYMBOL`, because `LOC` always allocates dynamically on the stack,
- a `DEFINING_IDENTIFIER` whose mode is a `REF` to rows and whose tag is not heap-backed, modeling declarations that imply stack allocation for referenced row values.

The walker intentionally does not recurse into nested `SERIAL_CLAUSE` or `ROUTINE_TEXT` nodes, because inner serial clauses account for themselves and routine bodies do not affect the outer serial clause's stack behavior.

## Dependencies

This file depends on:

- `a68.h` for parse-node macros, mode predicates like `IS_REF` and `HAS_ROWS`, and metadata such as `HEAP(TAX(p))`,
- `options.h` only for shared frontend configuration context,
- the prior semantic phases to have populated `MOID(p)` and `TAX(p)` accurately.

It does not depend on the scanner or standard-environment setup directly.

## Integration Points

This pass is lightweight but useful as a bridge from semantic shape to later execution/lowering decisions. The `DYNAMIC_STACK_ALLOCS` flag can inform code generation, runtime setup, or diagnostics for constructs whose elaboration may need dynamic stack storage.

Because it skips nested serial clauses and routine texts, it composes cleanly with recursive parse-tree structure rather than flattening stack-allocation facts globally.

## Risks

- The analysis is intentionally narrow. It only recognizes two explicit patterns, so it may under-approximate dynamic stack usage if future language features or lowering patterns allocate stack space indirectly.
- The ref-to-rows declaration heuristic depends on correct `MOID` and `HEAP` metadata from earlier phases.
- Since the pass stops on the first positive finding, it is optimized for boolean annotation rather than detailed provenance; callers cannot tell which subconstruct triggered the flag unless debug tracing is enabled.

## Test/Build Signals

Relevant signals are:

- serial clauses containing `LOC` generators should always end up with `DYNAMIC_STACK_ALLOCS = true`,
- declarations of non-heap row references should also set the flag,
- nested serial clauses should be annotated independently rather than contaminating the outer clause,
- enabling `SERIAL_DSA_DEBUG` should produce consistent trace output that matches the annotated clauses.
