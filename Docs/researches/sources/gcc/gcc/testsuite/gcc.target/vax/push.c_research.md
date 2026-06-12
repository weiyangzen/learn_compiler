# Research: sources/gcc/gcc/testsuite/gcc.target/vax/push.c

## Purpose
This test checks that the VAX backend emits native push instructions for an outgoing call sequence instead of synthesizing stack stores with explicit decrements. It is a compact quality-of-code regression test for argument setup.

## Important APIs/Data Structures
The file declares the external callee `bar(void (*)(void), int, int)` and defines `foo()`, which calls `bar` with a function pointer and two immediate integers. There are no extra data structures beyond the function prototype.

## Control Flow
`foo` consists of a single call expression. In the desired lowering, GCC pushes the three arguments with `pushl` and `pushab` before emitting `calls`, so the entire control flow is just entry, argument setup, call, and return.

## Dependencies
The test relies entirely on the VAX call-expansion path and the embedded DejaGnu harness directives (`/* { dg-do compile } */`, `/* { dg-final { scan-assembler "\[ \t\]+pushl\[ \t\]+\\\$0\n\[ \t\]+pushl\[ \t\]+\\\$1\n\[ \t\]+pushab\[ \t\]+foo\n" } } */`).

## Integration Points
It validates the backend's stack-argument emission rules for immediate integers and address constants. That matters because VAX has first-class push instructions, and using them is both shorter and more idiomatic than spelling out raw stack stores.

## Risks
The test is highly syntax-sensitive: semantically equivalent stack setup that uses different instructions will still fail. It also assumes the backend continues to prefer direct pushes over other legal forms.

## Test/Build Signals
Acceptance is a single assembler regex that looks for the ordered `pushl`, `pushl`, and `pushab` sequence. The file's explicit checks are: /* { dg-final { scan-assembler "\[ \t\]+pushl\[ \t\]+\\\$0\n\[ \t\]+pushl\[ \t\]+\\\$1\n\[ \t\]+pushab\[ \t\]+foo\n" } } */.
