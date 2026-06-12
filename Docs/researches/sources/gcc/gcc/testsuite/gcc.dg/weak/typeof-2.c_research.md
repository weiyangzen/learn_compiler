# Research: sources/gcc/gcc/testsuite/gcc.dg/weak/typeof-2.c

## Purpose
This compile-only GCC testsuite case checks GCC handling of weak symbols, aliases, and related diagnostics across declarations, definitions, and target support gates. Test typeof with __asm redirection. -mlongcall will cause us to place &baz3 in the CTR register. Using -mshort-calls avoids loading the function addresses in

## Important APIs/Data Structures
- Named functions in the file include `bar1`, `bar2`, `bar3`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `bar1` is a small harness helper for this file's regression scenario.
- `bar2` is a small harness helper for this file's regression scenario.
- `bar3` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-skip-if "" { powerpc*-*-* } { "-mlongcall" } { "" } }`; `{ dg-require-weak "" }`; `{ dg-require-alias "" }`; `{ dg-additional-options "-mshort-calls" { target epiphany-*-* } }`.
- Compiler features under test include `GCC attributes`, `inline asm / asm labels`.

## Integration Points
- The file integrates with target weak/alias support, assembler symbol emission, and in some cases link-time resolution or address-folding behavior.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-O2" }`
- `{ dg-additional-options "-mshort-calls" { target epiphany-*-* } }`
- `{ dg-final { scan-assembler-not "foo1" } }`; `{ dg-final { scan-assembler "baz1" } }`; `{ dg-final { scan-assembler-not "foo2" } }`
