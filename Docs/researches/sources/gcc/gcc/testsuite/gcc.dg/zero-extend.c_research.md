# Research: sources/gcc/gcc/testsuite/gcc.dg/zero-extend.c

## Purpose
This compile-only GCC testsuite case targets zero/sign-extension optimization and range reasoning in RTL or run-time behavior.

## Important APIs/Data Structures
- Named functions in the file include `cu8`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `cu8` is a small harness helper for this file's regression scenario.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-do compile { target mcore-*-* xtensa-*-* } }`.
- Compiler features under test include `dump-file scanning`.

## Integration Points
- The observable integration point is a dump or assembler scan, so the contract is about middle-end or RTL shape rather than only source-level semantics.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile { target mcore-*-* xtensa-*-* } }`
- `{ dg-options "-O1 -fdump-rtl-expand" }`
- `{ dg-final { scan-rtl-dump "zero_extend" "expand" } }`; `{ dg-final { scan-rtl-dump-not "sign_extend" "expand" } }`
