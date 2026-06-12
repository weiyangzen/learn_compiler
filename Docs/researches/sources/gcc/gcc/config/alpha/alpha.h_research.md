# Research: sources/gcc/gcc/config/alpha/alpha.h

## Purpose
This is the primary GCC target header for DEC Alpha. It defines the core ABI, register file, data layout, address legality, calling convention, assembler formatting, unwind metadata, and builtin preprocessor behavior that the rest of the Alpha backend assumes.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS()` emits Alpha CPU, feature, IEEE, and language-specific macros for the preprocessor.
- `enum processor_type`, `enum alpha_trap_precision`, `enum alpha_fp_rounding_mode`, and `enum alpha_fp_trap_mode` carry runtime target-selection state exposed as `alpha_cpu`, `alpha_tune`, `alpha_tp`, `alpha_fprm`, and `alpha_fptm`.
- Register and ABI model macros such as `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `FUNCTION_ARG_REGNO_P`, and `CUMULATIVE_ARGS` define allocator and calling-convention behavior.
- Backend hooks are routed through macros to Alpha-specific helpers including `alpha_preferred_reload_class`, `alpha_initial_elimination_offset`, `alpha_legitimize_reload_address`, `alpha_start_function`, `alpha_end_function`, `alpha_return_addr`, and `alpha_output_filename`.

## Control Flow
- GCC front-end preprocessing enters through `TARGET_CPU_CPP_BUILTINS()`, which branches on feature bits like `TARGET_CIX`, `TARGET_BWX`, `TARGET_FIX`, `TARGET_MAX`, `TARGET_IEEE`, and the selected processor family.
- Middle-end lowering consults layout and register macros continuously: promotion rules, stack alignment, elimination offsets, argument scanning, EH return registers, reload legality, and constant-address handling all come from this header.
- Final emission uses Alpha-specific assembly hooks for function begin/end, label formatting, case-vector emission, source filename output, and literal-sequence reset behavior.

## Dependencies
- Relies heavily on GCC-wide macros and RTL/tree helpers such as `GET_MODE_CLASS`, `TREE_CODE`, `gen_rtx_REG`, `plus_constant`, `crtl`, `stack_pointer_rtx`, and DWARF interfaces.
- Delegates real logic to backend implementation files through externs and macro hooks rather than embedding executable logic here.
- Subtarget overlays such as `linux.h`, `elf.h`, `openbsd.h`, and `vms.h` override portions of these defaults.

## Integration Points
- Serves as the common base header included by Alpha OS-specific target headers and by `tm.h` after configuration selection.
- Must stay consistent with machine descriptions noted in comments, especially the CPU attribute list in `alpha.md`.
- Driver and specs integration depend on option defaults like `OPTION_DEFAULT_SPECS` and target feature macros defined here.

## Risks
- Many contracts are encoded as preprocessor macros, so mismatches with implementation files or `.md` descriptions can silently miscompile rather than fail type checking.
- Register, elimination, and unwind definitions are tightly coupled; changing one without the others risks broken prologues, exception handling, or debugger views.
- Address-legitimacy rules are architecture-specific and subtle, especially around GP-relative addressing, explicit relocations, and frame-pointer elimination.

## Test/Build Signals
- The file itself is not a translation unit; validation comes from successful GCC target builds and Alpha backend tests exercising preprocessing macros, calling convention, reload, EH, and assembly output.
- Comments identify synchronization points worth testing explicitly: CPU attributes in `alpha.md`, jump-table behavior, and debugger offset handling.
