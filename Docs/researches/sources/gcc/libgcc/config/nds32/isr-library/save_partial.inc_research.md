# Research: sources/gcc/libgcc/config/nds32/isr-library/save_partial.inc

## Purpose
Defines `SAVE_PARTIAL`, the reduced interrupt-context save macro used when only a subset of the integer register frame needs to be preserved before transferring control to shared ISR code.

## Important APIs/Data Structures
- `SAVE_PARTIAL`: exported macro.
- `smw.adm`: saves the selected general registers and, in nested builds, the `IPC`/`IPSW` pair.
- `SAVE_USR_REGS`, `SAVE_MAC_REGS`, `SAVE_FPU_REGS`: extension-state helpers.
- `mfsr`: reads `IPC`, `IPSW`, and `ITYPE`.
- `r0`: loaded with the vector ID in the 4-byte-vector implementation.

## Control Flow
Like `SAVE_ALL`, this file has separate 4-byte-vector and non-4-byte implementations. In 4-byte-vector builds it pushes the tail of the general register file first, then `r0` through `r5`, then the optional user/MAC/FPU state, conditionally pushes `IPC` and `IPSW` for nested-interrupt configurations, and finally extracts the vector ID from `ITYPE` into `r0`. In non-4-byte builds it emits only the extension-state saves plus the conditional nested-state push, relying on the vector stub to have already handled the integer-register portion.

## Dependencies
- Feature flags: `__NDS32_ISR_VECTOR_SIZE_4__`, `__NDS32_REDUCED_REGS__`, `__NDS32_REDUCE_REGS`, `NDS32_NESTED`, `NDS32_NESTED_READY`.
- Helper macros for user/MAC/FPU state.
- Special registers `IPC`, `IPSW`, `ITYPE`.

## Integration Points
This macro is the save-side companion to `RESTORE_PARTIAL` and is meant for ISR paths that use a smaller frame than the full-context macros. Its stack layout must remain synchronized with that restore macro and with the vector-size-specific entry code that surrounds it.

## Risks
The partial-save contract is more fragile than the full-save path because it depends on external entry code to cover the omitted work in non-4-byte-vector builds. Nested-interrupt support adds another conditional frame segment; mismatched compile flags or restore ordering will break return-state restoration.

## Test/Build Signals
The main signals are successful assembly for each vector-size and nesting combination and interrupt-path tests that exercise nested and non-nested partial-save handlers. The file has no local assertions or standalone symbols.
