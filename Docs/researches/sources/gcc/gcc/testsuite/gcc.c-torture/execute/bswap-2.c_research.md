# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/bswap-2.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises aliasing, type punning, and optimizer visibility of memory accesses by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on partial_read_le32, partial_read_be32, fake_read_le32, fake_read_be32, incorrect_read_le32, incorrect_read_be32, main.

## Important APIs/Data Structures
Defined functions: partial_read_le32, partial_read_be32, fake_read_le32, fake_read_be32, incorrect_read_le32, incorrect_read_be32, main. Key data structures: typedefs `uint32_t, unsigned`, structs `bitfield, ok`, unions `bf_or_uint32`. GCC builtin entry points referenced directly: __builtin_abort. Compiler attributes influencing layout or optimization: noinline, noclone.

## Control Flow
Execution starts in `main`. `main` dispatches to partial_read_le32, partial_read_be32, fake_read_le32, fake_read_be32, incorrect_read_le32, incorrect_read_be32 before terminating through `return`, `exit`, or `abort`. Statement mix signals the shape of the scenario: if=9, else=1, return=8.

## Dependencies
GCC-specific compiler support is required for __builtin_abort.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Harness directives further constrain execution with dg-require-effective-target=int32plus.

## Risks
Key risks include representation-sensitive aliasing or type-punning assumptions may vary with strict-aliasing and target ABI rules; endianness or word-order assumptions can invalidate the scenario on less common targets; the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
DejaGNU directives present in source: dg-require-effective-target=int32plus. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
