# Research: sources/gcc/gcc/testsuite/gcc.dg/weak/weak-3.c

## Purpose
This compile-only GCC testsuite case checks GCC handling of weak symbols, aliases, and related diagnostics across declarations, definitions, and target support gates. test function addresses with __attribute__((weak))

## Important APIs/Data Structures
- Named functions in the file include `foo1a`, `foo1b`, `foo1c`, `foo1e`, `foo1f`, `ffoox1f`, plus 2 more helpers; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `foo1a`: test function addresses with __attribute__((weak))
- `foo1b`: test function addresses with __attribute__((weak))
- `foo1c`: test function addresses with __attribute__((weak))
- `foo1e`: test function addresses with __attribute__((weak))

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-require-alias "" }`; `{ dg-require-weak "" }`; `{ dg-skip-if "" { x86_64-*-mingw* } }`; `{ dg-skip-if PR119369 { amdgcn-*-* } }`.
- Compiler features under test include `GCC attributes`.

## Integration Points
- The file integrates with target weak/alias support, assembler symbol emission, and in some cases link-time resolution or address-folding behavior.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-fno-common -Waddress" }`
- `{ dg-final { scan-weak "ffoo1a" } }`; `{ dg-final { scan-weak "ffoo1b" } }`; `{ dg-final { scan-weak "ffoo1c" } }`
- Inline expectation markers: warnings=2.
