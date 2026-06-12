# Research: sources/gcc/gcc/config/i386/gnu-user64.h

## Purpose
This header defines GNU-user configuration for x86-64 and x32-capable targets. It selects assembler modes, linker emulations, dynamic linkers, multilib defaults, thread offsets, and `wchar_t` type behavior across 32-bit, 64-bit, and x32 ABIs.

## Important APIs/data structures
- Mode selectors: `SPEC_32`, `SPEC_64`, `SPEC_X32`
- `ASM_SPEC`
- `GNU_USER_TARGET_LINK_SPEC`, `LINK_SPEC`
- `MULTILIB_DEFAULTS`
- `TARGET_THREAD_SSP_OFFSET`, `TARGET_THREAD_SPLIT_STACK_OFFSET`
- `WCHAR_TYPE`

## Control flow
1. Uses preprocessor conditionals on `TARGET_64BIT_DEFAULT` and `TARGET_BI_ARCH` to derive which command-line mode combinations select 32-bit, 64-bit, or x32 assembly/linking.
2. Builds `ASM_SPEC` from those mode predicates.
3. Builds `GNU_USER_TARGET_LINK_SPEC` so the linker chooses the correct emulation and dynamic linker for each ABI flavor, while still honoring `-shared`, `-static`, and `-static-pie`.
4. Chooses a multilib default matching the configured default ABI.
5. Defines SSP and split-stack TLS offsets with separate values for i386, x32, and x86-64.
6. Sets `WCHAR_TYPE` based on `TARGET_LP64`.

## Dependencies
- Depends on `GNU_USER_LINK_EMULATION32/64/X32` and `GNU_USER_DYNAMIC_LINKER32/64/X32`.
- Consumed by GCC multilib, driver, and ABI layout machinery.

## Integration points
- Core configuration for GNU-user bi-arch x86 compilers.
- Must align with how runtime libraries and startup files are built for each ABI.

## Risks
- The mode-selection macros are dense and easy to misread; one condition change can redirect an entire ABI to the wrong linker emulation.
- TLS canary/split-stack offsets are libc contracts and differ across i386/x32/x86-64.
- Multilib defaults must match installation layout.

## Test/build signals
- Strong signals are multilib driver tests over `-m32`, `-m64`, and `-mx32`, plus runtime tests that confirm SSP works under each ABI.
