# Research: sources/gcc/gcc/config/h8300/linux.h

## Purpose
This header overlays the generic H8 target with Linux-specific defaults. It adjusts builtins, linker emulation selection, target defaults, floating-point mode, signed-char behavior, and label-prefix expectations for H8 Linux ports.

## Important APIs/data structures
The main macros are `TARGET_OS_CPP_BUILTINS`, `LINK_SPEC`, `TARGET_DEFAULT`, `DOUBLE_TYPE_MODE`, `DEFAULT_SIGNED_CHAR`, and `H8300_LINUX`. `LINK_SPEC` maps `-mh`, `-ms`, and `-msx` to Linux-specific emulation names, while `TARGET_DEFAULT` forces quickcall, 32-bit `int`, and H8/300H defaults.

## Control flow
This file contributes only preprocessor-time control flow. When included after the generic H8 header, it undefines and replaces selected macros so later target code and driver specs see Linux-specific semantics. The `H8300_LINUX` define is then consumed in `h8300.cc` to reject unsupported normal mode.

## Dependencies
It depends on the generic H8 target header and on GNU userland helper macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS`. It also assumes the option-mask names from the H8 backend remain stable.

## Integration points
Integration is primarily with the driver/spec layer and with backend option validation. The linker spec affects final link commands, the builtin macro affects preprocessing, and the `H8300_LINUX` marker changes runtime option checking inside `h8300_option_override`.

## Risks
The main risk is ABI drift between generic H8 assumptions and Linux expectations, especially because this file changes default `int` width, `double` mode, and signedness of `char`. Incorrect linker emulation strings would not fail until link time, and target-default changes can silently alter code generation for users who do not pass explicit flags.

## Test/build signals
Expected signals are successful preprocessing of Linux-targeted H8 builds and correct emitted linker options for `-mh/-ms/-msx`. Useful behavioral tests would check predefined macros, default type sizes, `char` signedness, and diagnostics for unsupported `-mn` on Linux.
