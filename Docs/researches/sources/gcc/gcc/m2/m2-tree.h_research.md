# Research: sources/gcc/gcc/m2/m2-tree.h

## Purpose
Defines convenience macros for manipulating selected GCC tree nodes used by the Modula-2 frontend.

## Important APIs/Data Structures
Includes GCC support headers and exposes macros such as `TRY_STMTS`, `TRY_HANDLERS`, `FN_TRY_BLOCK_P`, `HANDLER_PARMS`, `HANDLER_BODY`, `HANDLER_TYPE`, `STMT_EXPR_STMT`, and `EXPR_STMT_EXPR`. These macros wrap `TREE_OPERAND`, `TREE_TYPE`, and node-check helpers.

## Control Flow
There is no executable control flow. The header provides compile-time aliases that make frontend code clearer and less error-prone when walking exception handlers and statement-expression nodes.

## Dependencies
Depends on GCC tree infrastructure, garbage-collection support, and node-check macros like `TRY_BLOCK_CHECK`, `HANDLER_CHECK`, `STMT_EXPR_CHECK`, and `EXPR_STMT_CHECK`.

## Integration Points
Used by gm2 frontend code that builds or inspects GCC trees, especially around try/catch-like constructs and expression statements. It complements the tree-code extension in [m2-tree.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/m2-tree.def).

## Risks
These are thin macros over low-level tree access, so incorrect node kinds will still fail hard. Because they alias GCC internals rather than introducing stronger abstractions, refactors in upstream tree layouts can break them silently at compile time.

## Test/Build Signals
Build signal is successful frontend compilation against GCC's tree APIs. Useful validation is indirect through compiler tests that exercise exception constructs, statement expressions, and any Modula-2 lowering code that uses these accessors.
