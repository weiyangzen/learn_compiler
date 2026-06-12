# Research: sources/gcc/libgcc/config/rs6000/crtresxgpr.S

## Purpose
Restores nonvolatile general-purpose registers with matching CFI updates for exception-aware restore sequences.

## Important APIs/data structures
- Exports `_restgpr_14_x` through `_restgpr_31_x`.
- Emits CFI rules for GPR saves and the saved LR.

## Control flow
- Establishes CFA relative to `r11`, restores each GPR through a fallthrough chain, reloads LR and stack-pointer CFA state at the end, then returns.

## Dependencies
- Includes `ppc-asm.h`.

## Integration points
- Used in unwinder-visible epilog paths where raw GPR restoration and correct step-by-step unwind metadata are both required.

## Risks
- Any drift between actual restore sequence and CFI directives will cause unwind corruption.

## Test/build signals
- Best exercised by throwing exceptions through functions whose epilogs use these out-of-line helpers.

