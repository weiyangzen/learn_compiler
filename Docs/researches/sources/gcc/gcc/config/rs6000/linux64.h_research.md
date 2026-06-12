# Research: sources/gcc/gcc/config/rs6000/linux64.h

## Purpose
This header is the main Linux 64-bit rs6000 target configuration layer. It supports both pure 64-bit and bi-arch builds, sets ELFv1/ELFv2 behavior, chooses assembler/linker specs for `-m32` vs `-m64`, controls ABI-sensitive alignment/padding rules, and enables Linux-specific runtime features such as split stack and float128 handling.

## Important APIs/data structures
- Architecture mode macros: `TARGET_64BIT`, `DEFAULT_ARCH64_P`, `RS6000_BI_ARCH_P`, `TARGET_AIX`, `TARGET_USES_LINUX64_OPT`.
- Driver spec fragments: `ASM_SPEC`, `ASM_SPEC32`, `ASM_SPEC64`, `ASM_SPEC_COMMON`, `LINK_OS_LINUX_SPEC32`, `LINK_OS_LINUX_SPEC64`, `SUBSUBTARGET_EXTRA_SPECS`, `MULTILIB_DEFAULTS`.
- ABI/runtime controls: `ELFv2_ABI_CHECK`, `TARGET_HAS_TOC`, `ADJUST_FIELD_ALIGN`, `ROUND_TYPE_ALIGN`, `BLOCK_REG_PADDING`, `DRAFT_V4_STRUCT_RET`, `STACK_CHECK_PROTECT`, `PCREL_SUPPORTED_BY_OS`.
- Dynamic-linker selection macros cover glibc and musl separately for 32-bit and 64-bit.

## Control flow
The file configures several mutually exclusive branches:
- Non-biarch vs biarch determines whether `TARGET_64BIT` is fixed or chosen from options.
- Default-64 vs default-32 changes how `ASM_SPEC`/`LINK_OS_LINUX_SPEC` map `-m32` and `-m64`.
- Endianness selects Linux ELF emulations and default assembler flags.
- ELFv2 default selection changes the `GLIBC_DYNAMIC_LINKER64` path and `ELFv2_ABI_CHECK`.
At runtime generation time, GCC later consults these macros for layout, TOC handling, EH encoding, `__PPC64__` predefined macros, and target feature enablement.

## Dependencies
- Depends on rs6000 backend state such as `rs6000_elf_abi`, `rs6000_current_cmodel`, `dot_symbols`, `profile_kernel`, and `rs6000_special_round_type_align`.
- Uses generic GNU/Linux driver macros and libc selection helpers similar to `linux.h`.
- Requires binutils feature probes like `HAVE_LD_LARGE_TOC`, `HAVE_LD_NO_DOT_SYMS`, and target libc version macros.

## Integration points
- Central to GCC driver command synthesis for PowerPC Linux multilib toolchains.
- Coordinates with assembler/linker ABI expectations, especially TOC sections, function entry symbols, and dynamic linker names.
- Feeds frontend-visible builtins and predefined macros, including `_CALL_LINUX` in 64-bit non-dot-symbol mode.
- Enables Power10 prefixed PC-relative addressing only when OS ABI and code model permit it.

## Risks
- This file encodes a large amount of ABI policy; small changes can break compatibility across `-m32`, `-m64`, ELFv1, ELFv2, endianness, or libc variants.
- Misconfigured TOC section macros or function-size emission would destabilize assembly/link results.
- The conditional alignment and aggregate-padding rules are easy regression points because they affect calling convention and record layout.

## Test/build signals
- Good signals include multilib driver tests, predefined macro tests, dynamic-linker path checks, ABI layout tests, exception-handling encoding checks, and TOC/pcrel codegen tests.
- `TARGET_GLIBC_MAJOR/MINOR` gates split-stack and atomic FENV support.
- `HAVE_LD_*`, `LINUX64_DEFAULT_ABI_ELFv2`, and `TARGET_DEFAULT_LONG_DOUBLE_128` are key build-configuration signals that materially change behavior.
