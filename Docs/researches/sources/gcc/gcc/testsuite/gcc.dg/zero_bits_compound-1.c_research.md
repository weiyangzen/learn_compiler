# Research: sources/gcc/gcc/testsuite/gcc.dg/zero_bits_compound-1.c

## Purpose
This compile-only GCC testsuite case targets zero/sign-extension optimization and range reasoning in RTL or run-time behavior. Test whether an AND mask or'ed with the know zero bits that equals a mode

## Important APIs/Data Structures
- Named functions in the file include `foo`, `bar`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `foo` is a small harness helper for this file's regression scenario.
- `bar` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-do compile { target i?86-*-* x86_64-*-* s390*-*-* } }`; `{ dg-require-effective-target lp64 }`; `{ dg-final { scan-assembler-not "\\(and:" { target { ! { s390*-*-* } } } } }`; `{ dg-final { scan-assembler-not "\\tng?rk?\\t" { target { s390*-*-* } } } }`.
- Compiler features under test include `inline asm / asm labels`.

## Integration Points
- The observable integration point is a dump or assembler scan, so the contract is about middle-end or RTL shape rather than only source-level semantics.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile { target i?86-*-* x86_64-*-* s390*-*-* } }`
- `{ dg-options "-O3 -dP" }`
- `{ dg-final { scan-assembler-not "\\(and:" { target { ! { s390*-*-* } } } } }`; `{ dg-final { scan-assembler-not "\\tng?rk?\\t" { target { s390*-*-* } } } }`
