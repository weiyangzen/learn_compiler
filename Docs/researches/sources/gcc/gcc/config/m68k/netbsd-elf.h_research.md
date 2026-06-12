# Research: sources/gcc/gcc/config/m68k/netbsd-elf.h

## Purpose
`netbsd-elf.h` specializes the m68k backend for NetBSD targets that use the ELF object format. It combines base m68k behavior with NetBSD preprocessing/link-driver specs and a NetBSD-specific ABI mix for return registers, alignments, profiling, symbol syntax, and long-double handling.

## Important APIs/Data Structures
- OS builtins: `TARGET_OS_CPP_BUILTINS()` emits `NETBSD_OS_CPP_BUILTINS_ELF()`, `__m68k__`, `__SVR4_ABI__`, `__motorola__`, and `__HAVE_FPU__` when hard float is enabled.
- Driver specs: `SUBTARGET_EXTRA_SPECS` adds `netbsd_entry_point`, `CPP_SPEC` maps to `NETBSD_CPP_SPEC`, `ASM_SPEC` passes PIC-related `-k/-K`, and `LINK_SPEC` maps to `NETBSD_LINK_SPEC_ELF`.
- ABI/data layout overrides: `LONG_DOUBLE_TYPE_MODE`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `STACK_BOUNDARY`, `EMPTY_FIELD_BOUNDARY`, `BIGGEST_ALIGNMENT`, and `DEFAULT_PCC_STRUCT_RETURN`.
- Profiling and startup behavior: `FUNCTION_PROFILER` emits a PIC-aware call to `__mcount`, and `NETBSD_ENTRY_POINT` is `_start`.
- Assembler syntax and common/BSS output are largely copied from `m68kelf.h`.
- Return-value and debug overrides: `M68K_STRUCT_VALUE_REGNUM A0_REG`, `STATIC_CHAIN_REGNUM A1_REG`, `DEBUGGER_REGNO`, `FUNCTION_VALUE_REGNO_P`, `FUNCTION_VALUE`, `LIBCALL_VALUE`, and `NEEDS_UNTYPED_CALL`.

## Control Flow
- The header first publishes NetBSD/ELF-specific predefined macros and driver specs.
- It then overrides long-double behavior so 68020-class targets use `XFmode` while 68010-class targets fall back to `DFmode`.
- Assembly and ABI control flow follows copied-over ELF/SVR4 policies: jump tables stay in `.text`, structure returns use `a0`, and switch lowering can use the specialized `ASM_RETURN_CASE_JUMP` logic.
- Profiling emission branches on `flag_pic`: PIC code uses `__mcount@PLTPC`, while non-PIC uses direct `jbsr __mcount`.
- The later part of the file changes return-value rules so integral, pointer, and floating returns can be recognized in `d0`, `a0`, or `fp0` as appropriate.

## Dependencies
- Depends on generic NetBSD macros such as `NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, and `NETBSD_LINK_SPEC_ELF`, which must come from other NetBSD target headers.
- Depends on base m68k definitions from `m68k.h`, including `TARGET_68020`, `TARGET_COLDFIRE`, `TARGET_68881`, `A0_REG`, `A1_REG`, and `m68k_function_value`/`m68k_libcall_value`.
- Uses GCC driver state like `flag_pic` and assembly helpers like `asm_fprintf`, `assemble_name`, and `asm_output_aligned_bss`.

## Integration Points
- This header is the main ABI bridge between generic m68k code generation and NetBSD's ELF toolchain conventions.
- The copied `m68kelf.h` and `m68kv4` chunks make it tightly coupled to `m68k.cc` implementations of function-value logic and switch/jump emission.
- NetBSD profiling, entry-point, and PIC conventions integrate directly with the GCC driver and runtime startup path.
- Long-double mode selection affects frontend type lowering and user-visible ABI compatibility.

## Risks
- The file explicitly contains chunks "lifted" from `m68kelf.h` and `m68kv4.h`, so it has a real maintenance-drift risk if the originals evolve.
- ABI choices are a hybrid: it advertises `__SVR4_ABI__` while also matching NetBSD machine headers and debugger conventions, so careless refactoring can break either side.
- `LONG_DOUBLE_TYPE_MODE` changes based on CPU generation, which can create ABI differences across subtargets if multilib boundaries are not aligned with that choice.
- `FUNCTION_VALUE_REGNO_P` and `DEFAULT_PCC_STRUCT_RETURN` broaden the accepted ABI surface; callers and callees must agree exactly.

## Test/Build Signals
- Comments clearly document provenance and copied sections, which highlights areas most likely to need synchronized regression coverage.
- Successful target builds must exercise preprocessing, PIC assembly emission, profiling calls, and struct/pointer return conventions for this header to be trustworthy.
- The header is dense with driver specs and ABI overrides but contains no runtime checks; incorrect behavior would typically surface in generated assembly or cross-object linkage.
- The `FUNCTION_PROFILER` split between PIC and non-PIC is a concrete build signal that both code paths matter for target validation.
