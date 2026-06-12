# Research: sources/gcc/libgcc/config/i386/resms64fx.h

## Purpose
Defines hidden x86-64 MS/System V ABI bridge stubs that save or restore the nonvolatile GPR/XMM state expected by the Microsoft ABI according to a fixed save-area layout. These headers are included by wrapper `.S` files that choose AVX or non-AVX encodings.

## Important APIs/Data Structures
- A ladder of fall-through entry labels handles different suffix subsets of the preserved-register set.
- The body uses shared `SSE_SAVE` or `SSE_RESTORE` macros from `i386-asm.h`.
- Some variants also perform `leaveq` or restore `%rsp` from `%r10` before returning.

## Control Flow
The header emits several related stub entry points into one fall-through sequence. Earlier labels handle a larger preserved-register suffix, later labels enter deeper into the same body when fewer registers need to be saved or restored.

## Dependencies
Depends on `cet.h`, `i386-asm.h`, and exact agreement with compiler-generated save-area offsets for cross-ABI thunks.

## Integration Points
These headers are part of GCC's x86-64 ABI-transition support, where helper stubs preserve Microsoft nonvolatile state while crossing to or from System V code.

## Risks
Hardcoded save-area offsets and shared fall-through structure make these files extremely sensitive to layout drift.

## Test/Build Signals
Build signal is expansion into objects exporting the expected hidden save/restore stubs. Runtime signal is cross-ABI call coverage that validates preserved GPR/XMM state.
