# Research: sources/gcc/gcc/config/sparc/default64.h

## Purpose
This header flips the default SPARC code-generation mode to 64-bit.

## Important APIs/Data Structures
- Single macro `TARGET_64BIT_DEFAULT 1`.

## Control Flow
The macro affects downstream `#if` branches in other SPARC config headers so they choose 64-bit default `TARGET_DEFAULT`, multilib preference, assembler CPU defaults, and linker emulations.

## Dependencies
It relies on other SPARC headers checking `TARGET_64BIT_DEFAULT` when composing their specs and target flags.

## Integration Points
It is typically paired with `biarch64.h` or OS-specific SPARC headers to produce a compiler that can build both ABIs while preferring 64-bit mode.

## Risks
Changing the default mode affects ABI, library search paths, startup files, and predefined macros. If the surrounding toolchain or sysroot is not prepared for a 64-bit default, failures appear late and broadly.

## Test/Build Signals
Successful default-ABI tests, expected multilib defaults, and correct driver behavior when no explicit `-m32`/`-m64` is passed are the main signals.
