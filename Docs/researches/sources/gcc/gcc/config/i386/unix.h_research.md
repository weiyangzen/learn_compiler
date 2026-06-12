# Research: sources/gcc/gcc/config/i386/unix.h

## Purpose
This header establishes the common Unix assembler and target defaults shared by i386 Unix configurations. It defines comment syntax, section directives, global-label syntax, and baseline subtarget defaults for floating-point and long-double behavior.

## Important APIs/Data Structures
The main definitions are macros such as `SHIFT_DOUBLE_OMITS_COUNT`, `ASM_COMMENT_START`, `ASM_APP_ON`, `ASM_APP_OFF`, `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `GLOBAL_ASM_OP`, `TARGET_SUBTARGET_DEFAULT`, and `TARGET_SUBTARGET64_DEFAULT`. These macros collectively describe the generic Unix-facing assembler dialect and baseline target behavior.

## Control Flow
There is no runtime flow. The file is a pure configuration layer that later i386 target headers inherit and override. Its most meaningful decisions are static defaults: omit `%cl` in shift-double mnemonics, use slash-based comments, and default Unix i386 targets to 80387 arithmetic with IEEE FP and float returns, while 64-bit defaults to 128-bit `long double`.

## Dependencies
The header depends on the surrounding i386 backend for flags such as `MASK_80387`, `MASK_IEEE_FP`, `MASK_FLOAT_RETURNS`, and `MASK_128BIT_LONG_DOUBLE`. It also assumes later target headers may override some assembler syntax pieces, as `gas.h` does for shift-double operands.

## Integration Points
Many i386 OS-specific target headers inherit from this base and then selectively override pieces. The search results show explicit overrides in files such as `gas.h` and `lynx.h`, which confirms that this header is part of the shared baseline configuration stack for Unix-like i386 targets.

## Risks
Because this file is foundational, even small macro changes can propagate across many Unix targets. Comment syntax and section directive changes are particularly sensitive because they affect raw assembler output and may only fail when combined with a specific assembler flavor.

## Test/Build Signals
The file's effects are visible in generated assembly rather than executable code. Validation therefore depends on assembly-output tests across inheriting targets and on target headers that override individual defaults where needed.
