# Research: sources/gcc/gcc/config/i386/linux.h

## Purpose
This header provides the 32-bit Linux-specific linker emulation and musl/glibc dynamic loader paths used by the shared Linux GNU-user configuration.

## Important APIs/Data Structures
The exported constants are `GNU_USER_LINK_EMULATION`, `GLIBC_DYNAMIC_LINKER`, and `MUSL_DYNAMIC_LINKER`. They define `elf_i386` linking and the expected glibc and musl loader paths for i386 Linux.

## Control Flow
No control flow is implemented locally. Shared Linux driver-spec macros select these string constants when forming link commands.

## Dependencies
It depends on `linux-common.h` and the GNU-user Linux configuration framework that expects these constants. By design it is a narrow constant-definition layer.

## Integration Points
This file pairs with `linux-common.h` to complete the Linux/i386 target configuration. The common header handles spec composition, while this header contributes the ABI-specific linker and loader values.

## Risks
A loader-path mistake will not necessarily appear until program startup, which makes regression detection later than a compile failure. Differences between glibc and musl also mean both paths must stay current with the intended target runtime layout.

## Test/Build Signals
Useful signals are driver-spec tests for glibc versus musl configurations and link-line inspection for `elf_i386`. Runtime startup tests on each libc flavor provide the strongest verification.
