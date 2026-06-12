# Research: sources/gcc/gcc/config/sh/sh-protos.h

## Purpose
This header is the central declaration surface for the SH backend. It publishes backend helper prototypes, shared enums, lightweight analysis/result structs, and a few inline/template utilities used across SH implementation files and machine-description templates.

## Important APIs/Data Structures
- `enum sh_function_kind` classifies ordinary functions and special helper functions with GOT/static-linking constraints.
- The `RTX_CODE` section declares core backend helpers for branching, PIC address formation, block moves, string expansion, T-register handling, shifts, vector support, and instruction analysis.
- `struct set_of_reg` and template `sh_find_set_of_reg` encapsulate backward scanning for the defining instruction and source of a register.
- `struct sh_extending_set_of_reg` extends that result with sign/zero-extension metadata and helper methods for using extended or unextended values safely.
- `class sh_treg_insns` tracks the insns emitted when splitting T-register expressions and optionally owns a trailing `nott`.
- `struct function_symbol_result` returns paired symbol and label RTX objects from `function_symbol`.

## Control Flow
- Most of the file is declarative, but `sh_find_set_of_reg` contains nontrivial inline control flow: it walks insns with a caller-supplied step function, skips notes/debug insns, stops at barriers and calls, and can optionally chase register-to-register copies.
- `sh_treg_insns::remove_trailing_nott()` performs a small mutating action by removing the recorded trailing `nott` insn.
- The `unknown_cbranch_distance` and `infinite_cbranch_distance` constants define sentinel values for branch-distance analysis helpers.

## Dependencies
- Depends on GCC RTL, tree, and machine-mode types, guarded so heavy RTL declarations only appear when `RTX_CODE` is available.
- Shares declarations with implementation files such as `sh.cc`, `sh-c.cc`, and `sh-mem.cc`.
- Template logic relies on helper functions like `reg_set_p`, `set_of`, `BARRIER_P`, and `remove_insn` from GCC core.

## Integration Points
- Included broadly across the SH backend and by generated code/templates that need the declarations.
- Provides the contract between handwritten C++ backend files and machine-description emission patterns.
- Centralizes symbol-helper and analysis APIs so new SH backend features can reuse existing inspection utilities rather than duplicating them.

## Risks
- This header is a synchronization point: prototype drift between declarations here and definitions in source files causes compile or link failures.
- The inline/template analysis helpers are subtle, especially around post-increment memory, call boundaries, and copy chasing; incorrect changes can introduce miscompilations that are hard to localize.
- Because many helper declarations are consumed by machine-description templates, even naming changes can ripple widely through generated backend code.

## Test/Build Signals
- The first signal is successful compilation and linkage of the SH backend, since many files include this header.
- Regression tests should exercise the string/move expanders, branch-distance helpers, T-register splitting, and register-definition analysis indirectly through generated code.
- Header hygiene matters: builds that compile backend sources with and without `RTX_CODE` visibility help catch declaration-guard mistakes.
