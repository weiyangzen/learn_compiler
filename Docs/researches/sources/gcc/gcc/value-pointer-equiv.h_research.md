# Research: sources/gcc/gcc/value-pointer-equiv.h

## Purpose
This header declares a lightweight pointer-equivalence analysis utility for GIMPLE SSA walks. It gives clients a narrow API for asking what invariant address a pointer SSA name is equivalent to at a given point in control flow.

## Important APIs/Data Structures
The key type is class `pointer_equiv_analyzer`, which stores a `gimple_ranger *`, a vector of global pointer equivalences indexed by SSA version, and a pointer to an internal conditional-equivalence stack implementation. Its public APIs are the constructor, destructor, `enter`, `leave`, `visit_stmt`, and `get_equiv`. The inline helper `supported_pointer_equiv_p` recognizes pointer-typed SSA names.

## Control Flow
The header exposes a walk-oriented protocol: construct the analyzer, call `enter` when entering a basic block, feed statements to `visit_stmt`, query `get_equiv` as needed, and call `leave` when exiting the block. The actual branch and assignment reasoning lives in `value-pointer-equiv.cc`.

## Dependencies
The interface depends on GCC tree/GIMPLE types and `auto_vec`, but leaves implementation details hidden. It assumes the includer already has declarations for `gimple_ranger`, `basic_block`, `gimple`, and `tree`.

## Integration Points
The class is designed for middle-end passes that already traverse GIMPLE in dominance order and want extra pointer identity precision without invoking a heavier alias analysis. The exposed protocol makes it a small reusable helper rather than a standalone pass.

## Risks
Correct use depends on honoring the traversal discipline. Calling `get_equiv` outside the `enter`/`leave` scope model or on unsupported expressions will not produce meaningful results. The hidden implementation also means callers must trust the precedence rule noted in the comments: global equivalence overrides conditional equivalence.

## Test/Build Signals
The header itself has no tests. Validation comes from successful use in client passes and from the implementation behavior in `value-pointer-equiv.cc`.
