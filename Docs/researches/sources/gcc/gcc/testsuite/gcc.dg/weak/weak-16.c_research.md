# Research: sources/gcc/gcc/testsuite/gcc.dg/weak/weak-16.c

## Purpose
This compile-only GCC testsuite case checks GCC handling of weak symbols, aliases, and related diagnostics across declarations, definitions, and target support gates. From PR37280. NVPTX's weak is applied to the definition, not declaration.

## Important APIs/Data Structures
- Named functions in the file include `kallsyms_expand_symbol`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `kallsyms_expand_symbol` is a small harness helper for this file's regression scenario.

## Control Flow
Loop forms beyond `for` are present to cover CFG edges that differ from a simple counted loop.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-require-weak "" }`; `{ dg-skip-if "" { x86_64-*-mingw* } }`; `{ dg-skip-if "" { nvptx-*-* } }`; `{ dg-skip-if PR119369 { amdgcn-*-* } }`.
- Compiler features under test include `GCC attributes`.

## Integration Points
- The file integrates with target weak/alias support, assembler symbol emission, and in some cases link-time resolution or address-folding behavior.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-fno-common -Os" }`
- `{ dg-final { scan-weak "kallsyms_token_index" } }`; `{ dg-final { scan-weak "kallsyms_token_table" } }`
