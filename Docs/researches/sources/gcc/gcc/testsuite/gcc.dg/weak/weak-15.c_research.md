# Research: sources/gcc/gcc/testsuite/gcc.dg/weak/weak-15.c

## Purpose
This compile-only GCC testsuite case checks GCC handling of weak symbols, aliases, and related diagnostics across declarations, definitions, and target support gates. NVPTX's weak is applied to the definition, not declaration.

## Important APIs/Data Structures
- Named functions in the file include `user_a`, `b`, `user_b`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `user_a` is a small harness helper for this file's regression scenario.
- `b` is a small harness helper for this file's regression scenario.
- `user_b` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-require-weak "" }`; `{ dg-skip-if "" { x86_64-*-mingw* } }`; `{ dg-skip-if "" { nvptx-*-* } }`; `{ dg-skip-if PR119369 { amdgcn-*-* } }`.

## Integration Points
- The file integrates with target weak/alias support, assembler symbol emission, and in some cases link-time resolution or address-folding behavior.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-fno-common" }`
- `{ dg-final { scan-weak "a" } }`; `{ dg-final { scan-not-weak "b" } }`; `{ dg-final { scan-weak "c" } }`
