# Research: sources/gcc/gcc/ada/gcc-interface/ada-tree.def

## Purpose
Introduces GNAT-specific GCC tree codes needed to model Ada-only intermediate constructs and statement forms that do not exist in generic GCC trees.

## Important APIs/Data Structures
- Type/reference/expression nodes: `UNCONSTRAINED_ARRAY_TYPE`, `UNCONSTRAINED_ARRAY_REF`, `LOAD_EXPR`, `NULL_EXPR`, `PLUS_NOMOD_EXPR`, `MINUS_NOMOD_EXPR`, `POWER_EXPR`, `ATTR_ADDR_EXPR`.
- Statement nodes: `STMT_STMT`, `LOOP_STMT`, `EXIT_STMT`.
- Each entry uses `DEFTREECODE(name, printable_name, tree_class, operand_count)`.

## Control Flow
- This file is declarative metadata consumed by GCC’s tree-code generation machinery.
- Comments describe runtime meaning and operand layout, especially for loop and exit statements.
- Some nodes are explicitly transient and never reach generic GCC proper; they exist only during GNAT translation or lowering.

## Dependencies
- GCC tree-code infrastructure and tree classes like `tcc_type`, `tcc_expression`, `tcc_statement`.
- Consumers in the GNAT GCC interface that create, inspect, and gimplify these nodes.

## Integration Points
- Paired with `ada-tree.h`, which defines access macros and flag semantics for these codes.
- Supports `gigi` lowering of Ada unconstrained arrays, modulo-free arithmetic, and Ada loop constructs.

## Risks
- Operand-count or semantic mismatches between this file and `ada-tree.h`/consumers can corrupt tree handling.
- Transient nodes that “never reach GCC” are still vulnerable to accidental leakage into generic passes.

## Test/Build Signals
- Build signal is successful tree-code generation and inclusion in GCC.
- Compiler regression tests for loops, unconstrained arrays, fixed-point scale handling, and Ada attributes provide the real behavioral signal.
