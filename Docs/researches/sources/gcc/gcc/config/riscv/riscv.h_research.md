# Research: sources/gcc/gcc/config/riscv/riscv.h

## Purpose
This header is the central target contract for GCC's RISC-V backend. It defines target macros, ABI- and ISA-sensitive layout rules, register numbering and classes, calling-convention state, assembler formatting, stack and trampoline properties, and the hook-facing constants that other RISC-V backend translation units consume.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS`, `OPTION_DEFAULT_SPECS`, `DRIVER_SELF_SPECS`, and `ASM_SPEC` connect driver/CPP behavior to RISC-V option expansion helpers such as `riscv_expand_arch`, `riscv_expand_arch_from_cpu`, `riscv_default_mtune`, `riscv_multi_lib_check`, and `riscv_arch_help`.
- Register-space definitions: `FIRST_PSEUDO_REGISTER`, `GP_REG_*`, `FP_REG_*`, `V_REG_*`, special register numbers, `DWARF_FRAME_REGNUM`, and `DWARF_REG_TO_UNWIND_COLUMN`.
- Register-class model: `enum reg_class`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `BASE_REG_CLASS`, `INDEX_REG_CLASS`, and `REG_ALLOC_ORDER`.
- Calling-convention state: `enum riscv_cc` and `CUMULATIVE_ARGS`, plus argument/result register macros such as `GP_ARG_FIRST`, `FP_ARG_FIRST`, `V_ARG_FIRST`, `GP_RETURN`, and `FUNCTION_ARG_REGNO_P`.
- Global backend state exported from implementation files: `riscv_regno_to_class`, `riscv_slow_unaligned_access_p`, `riscv_vector_unaligned_access_p`, `riscv_stack_boundary`, `riscv_bytes_per_vector_chunk`, `riscv_vector_chunks`, and RVV size helpers like `BITS_PER_RISCV_VECTOR`.

## Control Flow
- Most logic here is declarative macro flow rather than runtime code. GCC reads these macros while expanding options, building RTL, classifying addresses/registers, selecting calling conventions, printing assembly, and generating unwind/debug information.
- Driver-time flow is encoded by `OPTION_DEFAULT_SPECS` and `DRIVER_SELF_SPECS`: command-line `-mcpu`, `-march`, `-mabi`, and related switches are rewritten or validated before the backend proper runs.
- Backend-time flow is guided by macro hooks such as `INITIAL_ELIMINATION_OFFSET`, `EPILOGUE_USES`, `REGISTER_TARGET_PRAGMAS`, `REGMODE_NATURAL_SIZE`, `HARD_REGNO_RENAME_OK`, and `STACK_DYNAMIC_OFFSET`, which delegate to implementation functions in other RISC-V source files.

## Dependencies
- Includes `config/riscv/riscv-opts.h` and depends on GCC core types/macros from the wider backend environment.
- References many implementation-side helpers not defined here, including `riscv_cpu_cpp_builtins`, `riscv_initial_elimination_offset`, `riscv_epilogue_uses`, `riscv_index_reg_class`, `riscv_regno_ok_for_index_p`, `riscv_regno_mode_ok_for_base_p`, `riscv_register_pragmas`, `riscv_regmode_natural_size`, and `riscv_remove_unneeded_save_restore_calls`.
- Encodes optional integration with RVV, TLS descriptors, Zicfiss/Zicfilp, XThead mem-indexing, and stack clash support through feature macros and exported state.

## Integration Points
- Consumed by nearly every RISC-V backend implementation file, machine description expansion path, and target hook registration path.
- Shapes emitted ABI-visible code: data type sizes, stack alignment, argument passing, return registers, unwind columns, trampoline size, and assembler syntax.
- Exposes extension-sensitive hooks for RVV and T-Head support via `OPTIMIZE_MODE_SWITCHING`, `HAVE_POST_MODIFY_DISP`, and `HAVE_PRE_MODIFY_DISP`.
- Influences front-end-visible behavior through target predefined macros and target pragmas.

## Risks
- ABI macros are high-risk: changes to `POINTER_SIZE`, stack boundaries, argument register counts, or DWARF mappings can silently break binary compatibility and debugging.
- Register-class or allocation-order mistakes can cause reload failures, invalid constraints, or poor code quality across large parts of the port.
- Declarative coupling is broad: a macro tweak here can invalidate assumptions in `.md` patterns, prologue/epilogue generation, assembler printing, or vector builtin code.
- Feature-gated macros for compressed instructions, RVV, TLS descriptors, and XThead addressing can create hard-to-debug configuration-specific regressions.

## Test/Build Signals
- Compile-time signals: this header is included transitively throughout the RISC-V backend, so macro/type inconsistencies surface quickly as compile failures.
- GCC tests most likely to move with edits here are RISC-V ABI tests, prologue/epilogue and unwind tests, RVV argument-passing tests, compressed-instruction codegen tests, and multilib/driver option tests.
- Build regressions can also appear in libgcc or runtime support because `IN_LIBGCC2` paths and trampoline constants are defined here.
