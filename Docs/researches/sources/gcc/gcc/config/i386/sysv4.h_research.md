# Research: sources/gcc/gcc/config/i386/sysv4.h

## Purpose
This header defines the base System V Release 4 target behavior for i386 GCC configurations. It establishes default assembler-file prologue behavior, debugger register numbering, BSS emission, and selected exception-handling address encodings.

## Important APIs/Data Structures
Important macros are `TARGET_ASM_FILE_START_FILE_DIRECTIVE`, `X86_FILE_START_VERSION_DIRECTIVE`, `DEBUGGER_REGNO`, `ASM_OUTPUT_ALIGNED_BSS`, and `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`. The last macro is the most behavior-rich: it emits special GOT/GOTOFF encodings for 4-byte data-relative EH addresses.

## Control Flow
The file is mostly declarative macro configuration. `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX` expands to a small decision block that checks the EH encoding and size, emits a long word plus either `@GOT` or `@GOTOFF`, and jumps to the caller-supplied `DONE` label once handled.

## Dependencies
This header depends on backend symbols such as `svr4_debugger_register_map`, `asm_output_aligned_bss`, `DW_EH_PE_datarel`, `DW_EH_PE_indirect`, `ASM_LONG`, and `assemble_name`. Those come from GCC's i386 backend and generic DWARF/varasm infrastructure.

## Integration Points
`i386elf.h` is described as derived from this file, and GCC core code uses related hooks in file-start emission, debugger register mapping, BSS output, and DWARF address emission. `dwarf2asm.cc` is one concrete integration site for the encoded-address macro.

## Risks
EH encoding hooks are sensitive because they affect unwind tables and linker relocations. A wrong condition or suffix here can compile successfully but yield broken exception propagation or dynamic linking. Since the behavior is macro-expanded into other code, debugging regressions can also be indirect.

## Test/Build Signals
The file influences assembler output, not runtime library code, so validation comes from generated assembly and EH/unwind tests on SVR4-like targets. The explicit `X86_FILE_START_VERSION_DIRECTIVE` setting also ties into file-start logic in `i386.cc`.
