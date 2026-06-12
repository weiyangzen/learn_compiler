# Research: sources/gcc/gcc/config/nds32/linux.h

## Purpose
Defines the Linux/glibc overlay for NDS32, including GNU userland builtins, dynamic-linker naming, PIE/linker behavior, and synchronization capability macros needed by libc-facing code.

## Important APIs/data structures
- `TARGET_LINUX_ABI 1`
- ABI-facing typedef overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`
- Dynamic linker construction:
  - `LD_SO_ENDIAN_SPEC`
  - `LD_SO_ABI_SPEC`
  - `GLIBC_DYNAMIC_LINKER`
- `LINK_SPEC` and `LINK_PIE_SPEC`
- `CPP_SPEC` adds `_REENTRANT` for `-pthread`
- Atomic/sync capability macros: `HAVE_sync_compare_and_swapqi/hi/si`

## Control flow
- Preprocessing uses GNU user builtins and injects `_REENTRANT` when `-pthread` is present.
- Dynamic-linker selection is computed from endianness defaults and ABI defaults, producing a runtime loader name like `/lib/ld-linux-nds32{be|le}{f?}.so.1`.
- `LINK_SPEC` handles endianness, shared/static selection, `-rdynamic`, dynamic-linker injection for non-static executables, and target-specific relax behavior.
- `LINK_PIE_SPEC` independently enables `-pie` when `pie` is requested and neither `fno-pie` nor `static` suppress it.
- Atomic/sync macros advertise availability to libc headers even though the operations are implemented as library functions rather than insn patterns.

## Dependencies
- Depends on GNU user target infrastructure and dynamic-linker macros such as `GNU_USER_DYNAMIC_LINKER`.
- Uses compile-time configuration macro `TARGET_ARCH_DEFAULT` to choose the ABI suffix behavior.
- Requires the surrounding NDS32 backend and runtime to supply the actual sync helper libraries.

## Integration points
- Used by Linux-targeted NDS32 toolchains.
- Bridges GCC option handling with glibc loader naming and atomic capability predefines expected by userspace.

## Risks
- Dynamic-linker naming is assembled from several compile-time/default-option fragments, so an inconsistent toolchain configuration can produce wrong loader paths.
- Advertising sync/atomic capabilities via macros relies on library implementations actually being available at link/runtime.
- PIE handling is split between `LINK_SPEC` and `LINK_PIE_SPEC`, which must remain consistent with GCC core expectations.

## Test/build signals
- Link tests should confirm correct `-dynamic-linker` paths across endianness and ABI combinations.
- Preprocessor tests should confirm `_REENTRANT` under `-pthread` and GNU user OS builtins.
- Atomic feature tests should confirm the expected `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_*` and lock-free macros become visible.
