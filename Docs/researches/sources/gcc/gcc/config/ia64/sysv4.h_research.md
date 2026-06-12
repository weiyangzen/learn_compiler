# Research: sources/gcc/gcc/config/ia64/sysv4.h

## Purpose
This header adapts the IA-64 backend to the SysV4/ELF ABI variant. It overrides generic ELF assembler directives, debug defaults, BSS/common emission, function entry/exit syntax, section selection, and scalar C type definitions to match IA-64 ELF assembler semantics.

## Important APIs/Data Structures
Important interfaces include `TARGET_INIT_LIBFUNCS`, `PREFERRED_DEBUGGING_TYPE`, `ASM_SPEC`, `ASM_OUTPUT_ALIGNED_DECL_LOCAL`, `ASM_OUTPUT_LABELREF`, `ASM_DECLARE_FUNCTION_NAME`, `ASM_DECLARE_FUNCTION_SIZE`, `TARGET_ASM_RELOC_RW_MASK`, and `TARGET_ASM_SELECT_RTX_SECTION`. It also exposes the external state variable `size_directive_output` and uses `ia64_asm_output_label` to decide whether label references get a trailing `#`.

## Control Flow
The file redirects control from generic varasm/final behavior into IA-64-specific output paths. Local-object emission selects `sbss` or `bss`, label references are decorated for the Intel assembler, function declarations become `.proc`/`.endp`, and relocation/section decisions are handed off to IA-64 helper functions.

## Dependencies
It depends on the generic IA-64 backend, ELF support, and assembler-facing helpers such as `ia64_start_function`, `ia64_reloc_rw_mask`, `ia64_select_rtx_section`, and `ia64_debugger_regno`. It also assumes SysV4 DWARF2 debugging and Intel assembler quirks that differ from more generic ELF backends.

## Integration Points
This file integrates with GCC’s asm-out layer, debug-info emission, section-switching logic, and front-end type model through redefinitions of `SIZE_TYPE`, `PTRDIFF_TYPE`, and `WCHAR_TYPE`. It is the main glue that makes the core IA-64 register/ABI model produce valid SysV4 assembly text.

## Risks
Assembler syntax mismatches are the main risk: the special `.stringz`, `.skip`, `.proc`, custom section declarations, and `#` suffix rules are brittle. Any inconsistency between section choice, label formatting, and relocation helpers can break assembly or produce invalid debug/unwind metadata.

## Test/Build Signals
Healthy signals are successful IA-64 ELF assembly with both GNU and Intel-flavored tool expectations, correct `.proc`/`.endp` emission, valid BSS placement for small data, and passing DWARF/debugger tests that rely on register-number mapping and label references.
