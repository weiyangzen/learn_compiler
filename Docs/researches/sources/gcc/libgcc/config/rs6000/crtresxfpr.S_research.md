# Research: sources/gcc/libgcc/config/rs6000/crtresxfpr.S

## Purpose
Restores nonvolatile floating-point registers while also updating DWARF unwind state for exception-aware restore paths.

## Important APIs/data structures
- Exports `_restfpr_14_x` through `_restfpr_31_x`.
- Uses detailed CFI directives such as `CFI_OFFSET`, `CFI_RESTORE`, and `CFI_DEF_CFA_REGISTER`.

## Control flow
- Starts with CFI describing all saved registers relative to `r11`, restores one register per labeled entry, reloads saved LR/CFA state near the end of the chain, then returns.

## Dependencies
- Includes `ppc-asm.h`.
- Assumes the exception path stack frame uses `r11` as CFA until the helper finishes.

## Integration points
- Serves exception-unwind-aware epilog sequences that need precise CFI updates during out-of-line register restoration.

## Risks
- CFI and instruction order must stay synchronized; otherwise unwinding through these helpers breaks even if raw register restoration still works.

## Test/build signals
- Inspect emitted `.eh_frame` and verify unwinding through exception paths that invoke these restore helpers.

