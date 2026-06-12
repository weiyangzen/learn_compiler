# Research: sources/gcc/gcc/config/mips/netbsd.h

## Purpose
This header adapts the generic MIPS backend to NetBSD ELF conventions. It overrides preprocessor builtins, linker/assembler specs, cache-flush naming, small-data defaults, and wchar-related type definitions to match NetBSD expectations.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()`: emits NetBSD OS builtins, underscore/GP/ABI macros, and `__LONG64` when applicable.
- Overridden `TARGET_CPU_CPP_BUILTINS()`: replaces the generic MIPS builtin policy with a less namespace-invasive NetBSD-specific version.
- `SUBTARGET_EXTRA_SPECS`: provides `netbsd_cpp_spec`, `netbsd_link_spec`, and `netbsd_entry_point`.
- `SUBTARGET_CPP_SPEC`, `LINK_SPEC`, `SUBTARGET_ASM_SPEC`: adapt cpp/as/ld behavior for NetBSD/MIPS.
- `NETBSD_ENTRY_POINT "__start"`.
- `MIPS_DEFAULT_GVALUE 0`: disables default small-data use because PIC is the default and `-G` conflicts with `-KPIC`.
- `CACHE_FLUSH_FUNC "_cacheflush"`.
- `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `WINT_TYPE`: force type definitions to match `<machine/ansi.h>`.

## Control flow
1. `TARGET_OS_CPP_BUILTINS` emits OS-level macros and ABI-specific `__mips_o32`, `__mips_eabi`, `__mips_n32`, `__mips_n64`, or `__mips_o64`.
2. `TARGET_CPU_CPP_BUILTINS` emits architecture, ISA revision, float, compression, processor, and endian macros while intentionally avoiding some generic MIPS defines.
3. `SUBTARGET_EXTRA_SPECS` names NetBSD-specific spec fragments, which `SUBTARGET_CPP_SPEC` and `LINK_SPEC` then consume.
4. `SUBTARGET_ASM_SPEC` adds `-KPIC` unless the user explicitly disables abicalls/PIC.
5. Type and cache-flush overrides align the generated code and headers with NetBSD runtime conventions.

## Dependencies
- Depends on NetBSD helper macros such as `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_LINK_SPEC_ELF`.
- Depends on core MIPS macros from `mips.h`, including `mips_abi`, `mips_isa`, `mips_isa_rev`, `TARGET_*`, and `MIPS_CPP_SET_PROCESSOR`.
- Assumes NetBSD assembler/linker and system headers use the conventions encoded here.

## Integration points
- Preprocessor integration with both OS and CPU builtin namespaces.
- Driver/linker integration through NetBSD-specific spec fragments.
- Runtime/system-header integration via wchar/wint definitions and cache flush symbol naming.
- ABI integration by defining ABI-specific macros in OS builtin handling rather than in the generic CPU builtin path.

## Risks
- The file explicitly diverges from generic `TARGET_CPU_CPP_BUILTINS`; merging generic behavior back in would reintroduce NetBSD namespace problems.
- Default PIC handling and `-G0` are coupled; changing one without the other can break assembly or small-data assumptions.
- ABI macro emission is split between OS and CPU builtin hooks, so edits must preserve that division.

## Test/build signals
- Preprocessing should show the NetBSD-specific macro set rather than the generic MIPS one.
- Link lines should include the expected `elf32{l,b}mip` selection and NetBSD link spec fragments.
- Header compatibility tests should confirm `wchar_t` and `wint_t` match NetBSD system definitions.
- PIC/default-small-data interactions should be validated with assembly and link tests.
