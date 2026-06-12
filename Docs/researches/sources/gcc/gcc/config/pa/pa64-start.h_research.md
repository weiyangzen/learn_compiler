# Research: sources/gcc/gcc/config/pa/pa64-start.h

## Purpose
This file is a tiny early-include switchboard that locks the PA target into 64-bit PA2.0 mode and removes runtime checks for 32-vs-64-bit selection.

## Important APIs/Data Structures
- `TARGET_64BIT = 1`.
- `TARGET_PA_11 = 1`.
- `TARGET_PA_20 = 1`.

## Control Flow
- Pure compile-time control: by defining these macros before broader PA headers are consumed, the backend takes the PA64/PA2.0 code paths everywhere else.

## Dependencies
- Intended to be included before `pa.h` logic that branches on these macros.

## Integration Points
- Simplifies later target code by eliminating dynamic `TARGET_64BIT` branching.
- Acts as the seed configuration for PA64-specific headers like `pa64-regs.h` and `pa64-hpux.h`.

## Risks
- Include-order mistakes would undermine its purpose.
- Because it hardwires PA2.0 assumptions, it must only be used for the fixed PA64 subtarget family.

## Test/Build Signals
- PA64 builds should not retain 32-bit fallback logic in generated code paths.
- A configuration mismatch would usually manifest as object-format or register-model failures early in bootstrap.
