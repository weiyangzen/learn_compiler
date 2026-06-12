# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_1.c

## Purpose
This file is the frontend diagnostics matrix for mixed ZA and ZT0 sharing contracts. It checks how `__arm_new`, `__arm_inout`, and `__arm_preserves` interact when a function has one state but attempts to call a callee that also shares the other state.

## Important APIs/Data Structures
- Important attributes are `__arm_inout("za", "zt0"), __arm_inout("za"), __arm_preserves("zt0"), __arm_inout("zt0"), __arm_preserves("za"), __arm_new("za", "zt0"), __arm_new("zt0", "za"), __arm_new("zt0"), and 1 more`.
- The helper declarations distinguish `share_za_zt0_*`, `share_za_preserve_zt0`, and `share_zt0_preserve_za` so the test can isolate missing-state diagnostics one dimension at a time.
- The file contains `4` expected call diagnostics and a handful of legal `__arm_new` declaration-order combinations.

## Control Flow
The early functions confirm that equivalent `__arm_new("za", "zt0")` spellings compose correctly across declarations and definitions. The later `new_zt0_*` and `new_za_*` functions intentionally call helpers that require a missing state, and each offending call site is annotated with the exact diagnostic expected from the frontend.

## Dependencies
- No headers are used; this is a type/call diagnostic test.
- `#pragma GCC target "+sme2"` enables ZT0-related state syntax.

## Integration Points
Integration is at the boundary between Arm state annotations and call checking. It proves GCC reasons about ZA and ZT0 independently instead of collapsing them into a single generic SME state bucket.

## Risks
The file validates only a small set of mixed-state combinations. As with other diagnostic tests, wording changes or broadened semantics can require updates even when the compiler stays correct.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Diagnostic expectations: 4 errors, 0 warnings, 0 messages, 0 `dg-bogus` guards, and 0 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.
