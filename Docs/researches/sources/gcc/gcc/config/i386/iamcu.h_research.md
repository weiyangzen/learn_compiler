# Research: sources/gcc/gcc/config/i386/iamcu.h

## Purpose
This header specializes the i386 target for the Intel MCU psABI. It forces the `iamcu` machine mode, selects matching assembler and linker options, adjusts startup/runtime objects, and customizes exception-handling address encoding behavior.

## Important APIs/Data Structures
Key macros are `TARGET_SUBTARGET_DEFAULT`, `TARGET_ASM_FILE_START_FILE_DIRECTIVE`, `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `ASM_OUTPUT_ALIGNED_BSS`, `SUBALIGN_LOG`, and `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`. Type-layout macros such as `SIZE_TYPE`, `PTRDIFF_TYPE`, and `WCHAR_TYPE` lock the ABI-facing C type model.

## Control Flow
The driver expands the assembler, linker, library, and startup specs to target `elf_iamcu`. During assembly and EH emission, macro hooks change file prologues, BSS output, and the handling of `DW_EH_PE_datarel` encoded addresses.

## Dependencies
This file depends on generic i386 machinery and on GCC assembly helpers like `asm_output_aligned_bss`, `assemble_name`, and `XSTR`. It also assumes DWARF EH encoding constants and backend support for the `MASK_IAMCU` target bit.

## Integration Points
`iamcu.h` is integrated by target configuration files that need the MCU psABI rather than the normal desktop x86 ABI. Its type definitions and driver specs must line up with the corresponding runtime objects, linker emulation, and libc/gloss environment.

## Risks
The psABI is deliberately narrower than standard IA-32, so inheriting unsupported instructions or runtime defaults from generic x86 can break binaries. The custom EH encoding path is also sensitive: a wrong relocation style can produce unusable unwinding metadata.

## Test/Build Signals
Signals include successful `-march=iamcu` compilation and linking, correct `crt0`/`libgloss` selection, and EH/unwind tests that inspect emitted relocations. Type-layout compatibility with the psABI is another important validation area.
