# Research: sources/gcc/gcc/config/i386/sol2.h

## Purpose
This header defines the Solaris 2 i386/x86-64 GCC target customizations. It overrides generic x86 ELF behavior to match Solaris assembler, linker, TLS, unwinding, profiling, section, and startup conventions.

## Important APIs/Data Structures
The file is macro-driven rather than function-driven. Important definitions include `SUBTARGET_OPTIMIZATION_OPTIONS`, `STACK_REALIGN_DEFAULT`, `ASM_PREFERRED_EH_DATA_FORMAT`, `EH_TABLES_CAN_BE_READ_ONLY`, `TARGET_SUN_TLS`, `CC1_SPEC`, `ASM_CPU_SPEC`, `ASM_SPEC`, `ENDFILE_ARCH_SPEC`, `REGISTER_SUBTARGET_PRAGMAS`, `ASM_OUTPUT_DEF_FROM_DECLS`, `ASM_DECLARE_OBJECT_NAME`, `ASM_OUTPUT_ALIGNED_DECL_COMMON`, `ASM_OUTPUT_CALL`, and `TARGET_ASM_NAMED_SECTION`. It also defines Solaris-specific section and linker behavior such as `ARCH64_SUBDIR`, emulation names, COMDAT handling, and `MCOUNT_NAME`.

## Control Flow
The file uses preprocessor conditionals to choose between Sun assembler and GNU assembler behavior and to distinguish 32-bit from 64-bit mode. Many macros expand to small control structures used later by GCC proper: for example, `ASM_OUTPUT_DEF_FROM_DECLS` emits an alias and then conditionally marks it local if the declaration is not public, and `ASM_OUTPUT_ALIGNED_DECL_COMMON` conditionally switches away from TLS sections before delegating to `x86_elf_aligned_decl_common`.

## Dependencies
This header depends on target-wide GCC state and hooks such as `flag_pic`, `TARGET_64BIT`, `DECL_THREAD_LOCAL_P`, `in_section`, `SECTION_TLS`, `x86_elf_aligned_decl_common`, `ix86_print_operand`, `solaris_register_pragmas`, `i386_solaris_elf_named_section`, and `solaris_file_end`. It also assumes DWARF EH encoding constants and the surrounding i386 target configuration framework.

## Integration Points
The file sits on top of generic i386/x86-64 configuration and explicitly overrides defaults from `x86-64.h`. GCC core code consumes several macros here, including the file-start behavior in `i386.cc`, aligned common emission in `varasm.cc`, DWARF emission in `dwarf2asm.cc`, and Solaris-specific named section handling in the target backend.

## Risks
Platform headers like this can silently diverge from current assembler/linker behavior because most logic is encoded in macros rather than type-checked code. TLS handling is a particularly sensitive area: the file intentionally works around Solaris assembler bugs and syntax differences, so regressions can appear as link failures or misassembled TLS objects rather than clear compile errors. The many `HAVE_SOLARIS_AS` and `HAVE_SOLARIS_LD` branches also mean configuration coverage matters.

## Test/Build Signals
The file contains several explicit build-policy signals: Solaris rejects `-mx32`, AddressSanitizer is rejected for 64-bit via `ASAN_REJECT_SPEC`, old assemblers change EH encoding and jump-table placement, and Sun assembler compatibility requires `-xbrace_comment=no` for AVX512 syntax. Meaningful validation comes from Solaris-target configure probes, assembler/linker tests, and target-specific compile/link tests rather than any local executable code.
