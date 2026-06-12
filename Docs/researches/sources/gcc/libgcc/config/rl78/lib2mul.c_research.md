# Research: sources/gcc/libgcc/config/rl78/lib2mul.c

## Purpose
Configures and instantiates a small-word multiplication helper family for RL78 by including `rl78-mul.h`.

## Important APIs/data structures
- Sets `UINT_TYPE` to `uint08_type`, `BITS_MINUS_1` to `7`, and `NAME_MODE` to `qi`.
- The included header defines the exported `__mulqi3`-style implementation via macro expansion.

## Control flow
- No executable logic appears directly in this file; it parameterizes the multiply template and includes it.

## Dependencies
- Depends on `rl78-mul.h` for the actual shift-add multiplication algorithm.

## Integration points
- Supplies byte-width multiplication builtins used by the RL78 libgcc runtime when the compiler lowers narrow multiply operations.

## Risks
- The correctness surface is in the macro parameters: a wrong width or signedness would instantiate the wrong helper ABI.

## Test/build signals
- Build success depends on `rl78-mul.h` compiling cleanly with `qi`-mode parameters.
- Useful runtime checks multiply values near `0x00`, `0x01`, `0x7f`, `0x80`, and `0xff`.

