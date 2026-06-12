# Research: sources/gcc/libgcc/config/rs6000/darwin-gpsave.S

## Purpose
Provides Darwin PowerPC out-of-line save/restore helpers for nonvolatile general-purpose registers.

## Important APIs/data structures
- Exports private `saveGPR`, `restGPR`, and `restGPRx`.
- Uses `GPR_BYTES` and `SAVED_LR_OFFSET` from `darwin-asm.h`.

## Control flow
- `saveGPR` stores `r13`-`r31` relative to `r11`.
- `restGPR` restores `r13`-`r31`.
- `restGPRx` restores the same set but also reloads LR from the caller frame and returns, with the LR restore intentionally positioned near the `r30` slot for offset-based entry use.

## Dependencies
- Includes `darwin-asm.h`.

## Integration points
- Used by Darwin-generated prologs/epilogs and exception-handling glue.

## Risks
- As with the FPR helper, callers depend on internal label offsets and instruction count stability.

## Test/build signals
- Should be exercised by compiler-generated code that spills varying GPR ranges and by EH paths using `restGPRx`.

