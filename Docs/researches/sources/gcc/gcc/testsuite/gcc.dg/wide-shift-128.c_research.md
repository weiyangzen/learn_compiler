# Research: sources/gcc/gcc/testsuite/gcc.dg/wide-shift-128.c

## Purpose
This compile-only GCC testsuite case checks middle-end combine behavior for widened shifts so the resulting RTL does not regress into extra OR operations.

## Important APIs/Data Structures
- Named functions in the file include `load2`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `load2` is a small harness helper for this file's regression scenario.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-do compile { target aarch64*-*-* mips64*-*-* sparc64*-*-* } }`; `{ dg-require-effective-target int128 }`.
- Compiler features under test include `dump-file scanning`.

## Integration Points
- The observable integration point is a dump or assembler scan, so the contract is about middle-end or RTL shape rather than only source-level semantics.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile { target aarch64*-*-* mips64*-*-* sparc64*-*-* } }`
- `{ dg-options "-O2 -fdump-rtl-combine" }`
- `{ dg-final { scan-rtl-dump-not "ior" "combine" } }`
