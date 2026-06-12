# Research: sources/gcc/gcc/config/i386/gnu-user.h

## Purpose
This header specializes GNU-user configuration for 32-bit i386 targets. It defines assembler mode selection, debugger register mapping, ABI type macros, linker specs, EH address encoding behavior, and thread-local canary/split-stack offsets for supporting libcs.

## Important APIs/data structures
- `TARGET_ASM_FILE_START_FILE_DIRECTIVE`, `ASM_COMMENT_START`, `DEBUGGER_REGNO`
- `MCOUNT_NAME`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`
- `ASM_SPEC`, `SUBTARGET_EXTRA_SPECS`, `GNU_USER_TARGET_LINK_SPEC`, `LINK_SPEC`
- `ASM_OUTPUT_ALIGNED_BSS`, `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`
- `TARGET_THREAD_SSP_OFFSET`, `TARGET_THREAD_SPLIT_STACK_OFFSET`

## Control flow
The file operates through target macro definitions:
1. Sets basic assembler/comment/debug defaults for GNU-user i386.
2. Defines 32-bit assembler mode and optional `-msse2avx` translation.
3. Binds linker emulation and dynamic linker paths through `SUBTARGET_EXTRA_SPECS`.
4. Constructs the main GNU-user link spec with handling for `-shared`, `-static`, `-static-pie`, and `-rdynamic`.
5. Customizes EH data-relative address emission for 32-bit GOT/GOTOFF encodings.
6. Provides thread offsets when the libc supplies stack protector support.

## Dependencies
- Depends on `GNU_USER_LINK_EMULATION` and `GNU_USER_DYNAMIC_LINKER` provided by lower-level target headers.
- Uses backend globals such as `debugger64_register_map`, `svr4_debugger_register_map`, and DWARF EH constants.

## Integration points
- Affects GCC driver invocation, assembler output, EH table formatting, and libc-specific SSP/split-stack integration for 32-bit GNU-user targets.

## Risks
- Linker spec errors break virtually every produced executable.
- EH encoded-address emission is delicate and target-format specific.
- Thread-offset constants must match the actual libc TLS layout.

## Test/build signals
- Good signals are driver tests, EH encoding assembly tests, and stack protector runtime tests on GNU-user i386 targets.
