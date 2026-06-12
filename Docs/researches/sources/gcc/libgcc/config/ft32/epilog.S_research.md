# Research: sources/gcc/libgcc/config/ft32/epilog.S

## Purpose
This file provides reusable FT32 epilogue helper entry points that restore saved registers and optionally discard a fixed stack area before returning.

## Important APIs/Data Structures
- Exports `__epilog_$r13` through `__epilog_$r28`, `__epilog24`, and `__epilog24_$r13` through `__epilog24_$r28`.
- Uses macros `e` and `f` to generate the family of helpers.

## Control Flow
- Plain epilogue helpers pop one designated register and fall through to return.
- `__epilog24` variants first add `24` to the stack pointer, then jump to the matching plain epilogue helper.

## Dependencies
- Depends on FT32 calling convention and the compiler's expectation that out-of-line epilogues use these exact symbol names.

## Integration Points
- Called by FT32-generated code when prologue/epilogue sharing is enabled.
- Complementary to `ft32/prolog.S`.

## Risks
- Symbol naming must match compiler emission patterns exactly.
- Wrong stack adjustment would corrupt returns for every caller using these helpers.

## Test/Build Signals
- Function prologue/epilogue generation tests and stack-unwind smoke tests are relevant.
