# Research: sources/gcc/gcc/config/i386/gnu.h

## Purpose
This header supplies GNU-system specifics for 32-bit i386 ELF targets, notably linker emulation, default dynamic linker paths, and thread-offset hooks when the libc provides stack protector support.

## Important APIs/data structures
- `GNU_USER_LINK_EMULATION`
- `GNU_USER_DYNAMIC_LINKER`
- `TARGET_THREAD_SSP_OFFSET`
- `TARGET_CAN_SPLIT_STACK`
- `TARGET_THREAD_SPLIT_STACK_OFFSET`

## Control flow
The file is a compact macro layer:
1. Sets the linker emulation to `elf_i386`.
2. Sets the default dynamic linker path to `/lib/ld.so`.
3. When `TARGET_LIBC_PROVIDES_SSP` is present, defines the stack protector guard offset and split-stack support/offset, with split-stack additionally gated by glibc and GAS CFI support.

## Dependencies
- Depends on libc feature macros and assembler capability macros defined elsewhere in the target configuration.
- Intended to be included by higher-level GNU-user i386 headers.

## Integration points
- Feeds linker spec expansion and TLS-layout-sensitive runtime support on GNU i386 systems.
- Acts as a lower-level building block under `gnu-user.h`.

## Risks
- Dynamic linker path and thread offsets are external ABI contracts.
- Small file, but any change has target-wide effect because higher-level specs inherit it.

## Test/build signals
- Signals come from driver-spec tests and stack protector/split-stack builds on GNU i386 systems.
