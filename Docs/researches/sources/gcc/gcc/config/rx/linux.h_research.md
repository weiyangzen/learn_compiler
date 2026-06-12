# Research: sources/gcc/gcc/config/rx/linux.h

## Purpose
This header defines the Linux-target configuration layer for GCC's Renesas RX backend. It adds Linux-oriented predefines, assembler and section directives, symbol emission rules, and object metadata behavior on top of the base RX target.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS()` defines `__RX__`, RX CPU assertions, endianness macros, double-width macros, and `__RX_FPU_INSNS__` when allowed.
- `CC1_SPEC` rejects `-fpu` when `mcpu=rx200` is selected.
- `ASM_SPEC` forwards endian, double-size, small-data, and relaxation options to the assembler.
- Section macros define `.data`, `.data2`, `.rodata`, `.bss`, `.bss2`, `.text`, `.init_array`, and `.fini_array` placement and alignment.
- Output macros such as `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_ADDR_VEC_ELT`, `ASM_OUTPUT_SIZE_DIRECTIVE`, `ASM_OUTPUT_TYPE_DIRECTIVE`, `ASM_OUTPUT_EXTERNAL`, `ASM_OUTPUT_ALIGNED_COMMON`, and `ASM_OUTPUT_LIMITED_STRING` tailor ELF assembly emission for RX Linux.

## Control Flow
The main flow is again option-driven macro expansion. `TARGET_CPU_CPP_BUILTINS()` emits predefines conditionally based on `rx_cpu_type`, `TARGET_BIG_ENDIAN_DATA`, `TARGET_64BIT_DOUBLES`, and `ALLOW_RX_FPU_INSNS`. `CC1_SPEC` performs an early compatibility check for RX200 plus `-fpu`. The remainder of the file is procedural assembly-emission macros that format labels, strings, sizes, alignment, and common symbols for the output stream.

## Dependencies
- The file directly includes `config/rx/rx.h`.
- It depends on backend state such as `rx_cpu_type`, `TARGET_BIG_ENDIAN_DATA`, `TARGET_64BIT_DOUBLES`, and `ALLOW_RX_FPU_INSNS`.
- Assembly helpers rely on generic GCC support routines like `assemble_name`, `default_elf_asm_output_external`, and tables like `ESCAPES`.

## Integration Points
- This header is the glue between the generic RX backend and a Linux/ELF toolchain.
- It integrates preprocessor identity, assembler flags, section naming, ELF symbol metadata, and debug defaults in one OS-specific layer.

## Risks
- The file encodes multiple ABI-significant choices in predefines and assembler flags. A mismatch between emitted macros and runtime or libc expectations would be subtle and broad.
- The `CC1_SPEC` rejection for RX200 FPU use is a valuable safety check; weakening it would allow invalid hardware assumptions into builds.
- Custom string and size/type emission macros can produce assembler incompatibilities if the target assembler dialect diverges.

## Test/Build Signals
- Positive signals include correctly emitted RX endianness and double-size predefines, accepted ELF section directives, and successful assembly with or without `-mrelax`.
- The explicit error for `mcpu=rx200` plus `-fpu` is the clearest negative build signal.
- `PREFERRED_DEBUGGING_TYPE` is undefined here, so debug-format behavior should be checked through build outputs rather than assumed from the base target.
