# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-3.c

## Purpose
This compile-only ia32 test ensures GCC does not emit a problematic jump-through-import-register form when tail-calling a possibly `dllimport` function on Windows.

## Important APIs/Data Structures
The only API surface is external `foo(int)`, optionally marked `__declspec(dllimport)` under `_WIN32`, and wrapper `bar(int)`.

## Control Flow
`bar` simply forwards to `foo(a)` and returns. That shape invites tail-call optimization, but import thunk mechanics on Windows can complicate the implementation. The final scan forbids `jmp .%eax`, which would indicate an undesirable indirect jump form.

## Dependencies
The file depends on ia32 code generation and conditional compilation for Windows import semantics.

## Integration Points
It is a target-specific sibling-call regression covering the intersection of tail calls and PE/COFF import handling.

## Risks
The test does not pin the exact desired call sequence, only a forbidden one. Backend changes that choose another suboptimal but scan-safe sequence would still pass.

## Test/Build Signals
Success is compile-only on ia32 with no `jmp .%eax` in the generated assembly.
