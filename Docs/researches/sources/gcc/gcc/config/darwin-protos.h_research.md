# Research: sources/gcc/gcc/config/darwin-protos.h

## Purpose
Declares the Darwin target-side interfaces shared across GCC components. It is the forward-declaration hub for section management, Mach-O PIC helpers, pragma handlers, file/asm hooks, CFString support, builtin patching, and Darwin-specific target utilities.

## Important APIs/Data Structures
- Section and Mach-O interfaces: `darwin_init_sections`, `machopic_*`, `darwin_function_section`, `darwin_tm_clone_table_section`, `darwin_asm_named_section`, `darwin_unique_section`.
- EH and DWARF helpers: `darwin_emit_unwind_label`, `darwin_emit_except_table_label`, `darwin_make_eh_symbol_indirect`, `darwin_asm_output_dwarf_delta`, `darwin_asm_output_dwarf_offset`.
- Front-end integrations: pragma handlers, `darwin_cpp_builtins`, `darwin_init_cfstring_builtins`, `darwin_fold_builtin`, `darwin_build_constant_cfstring`.
- Variable and visibility output helpers: `darwin_output_aligned_bss`, `darwin_asm_output_aligned_decl_local`, `darwin_asm_output_aligned_decl_common`, `darwin_assemble_visibility`.
- `enum darwin_external_toolchain { DET_UNKNOWN, CCTOOLS, DWARFUTILS, LLVM, CLANG }` categorizes external assembler/debug tool sources.

## Control Flow
The header has no runtime behavior. Its main compile-time control flow is conditional declaration blocks guarded by `#ifdef RTX_CODE` and `#ifdef TREE_CODE`, which avoid pulling in incompatible types unless the including translation unit has those definitions visible.

## Dependencies
- Relies on GCC core types such as `tree`, `rtx`, `section`, and `machine_mode`.
- Inclusion context must provide the type definitions enabled by `RTX_CODE` or `TREE_CODE`.

## Integration Points
- Included by Darwin target implementation files and target headers so macros in `darwin.h` can reference concrete function symbols.
- Provides the shared contract that ties `darwin.h`, `darwin.cc`, `darwin-c.cc`, and language-specific Darwin files together.

## Risks
- This header is broad; declaration drift is a real maintenance risk because many target hooks depend on exact signatures.
- The conditional declaration scheme is efficient but fragile if a caller expects a prototype while omitting the corresponding type-definition macro setup.

## Test/Build Signals
- No direct tests.
- Strong compile-time signal value: mismatched declarations, missing includes, or wrong guard usage would break Darwin target builds quickly.
