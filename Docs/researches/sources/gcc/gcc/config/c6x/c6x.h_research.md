# Research: sources/gcc/gcc/config/c6x/c6x.h

## Purpose
This header is the compile-time contract for the TI C6X GCC port. It defines the target’s feature bits, storage layout, register file model, calling convention, addressing constraints, assembler syntax, small-data policy, and many macro hooks that GCC reads before dispatching into helper functions implemented in `c6x.cc`.

## Important APIs/Data Structures
The file defines ISA feature masks such as `C6X_INSNS_C64X`, `C6X_INSNS_C67X`, and `C6X_INSNS_ATOMIC`, along with convenience predicates like `TARGET_FP` and `TARGET_MPY32`. Register allocation is described through `FIRST_PSEUDO_REGISTER`, fixed/call-used register tables, `enum reg_class`, `REG_CLASS_CONTENTS`, and helpers like `A_REGNO_P` and `B_REGNO_P`.

Calling convention state is carried by `struct c6x_args`, used as `CUMULATIVE_ARGS`, and by `struct machine_function`, which currently records sibling-call presence. The header also exposes important externs including `c6x_insn_mask`, `c6x_arch`, `debugger_register_map`, and `c6x_initial_flag_pic`.

## Control Flow
Most of the “control flow” here is macro expansion inside GCC passes. `TARGET_CPU_CPP_BUILTINS()` emits preprocessor defines based on CPU, endianness, and DSBT mode. Register allocation and reload consult the register classes and allocation order. Argument lowering uses `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `BLOCK_REG_PADDING`, and elimination macros. Assembly output uses macros such as `ASM_DECLARE_FUNCTION_NAME`, `ASM_OUTPUT_ALIGNED_DECL_LOCAL`, and case-vector emitters. EH and unwind handling route through return-address macros and DWARF-related definitions.

## Dependencies
This header depends on target enums and register numbers from surrounding C6X target headers and generated descriptions. Many macros call helper functions that are defined in `c6x.cc`, including `c6x_return_addr_rtx`, `c6x_initial_elimination_offset`, `c6x_final_prescan_insn`, and section/layout helpers. It also assumes generic GCC ELF infrastructure such as `elfos.h`, section objects, and DWARF helpers.

## Integration Points
`config.gcc` includes this header for `tic6x` targets through the normal target header path, while `elf-common.h`, `elf.h`, and `uclinux-elf.h` layer OS and object-format policy on top. `c6x.cc` implements the function-level helpers and `TARGET_*` hooks that this header references. Generated machine descriptions and scheduler attributes depend on register-class and mode assumptions declared here.

## Risks
The file is macro-dense and tightly coupled to backend implementation details. ABI breakage can come from seemingly small edits to register classes, padding rules, or return-address conventions. Several policies are duplicated across macros and runtime hook code, especially around small data, PIC behavior, and big-endian aggregate handling, so drift between `c6x.h` and `c6x.cc` is a real maintenance risk.

## Test/Build Signals
The header is compiled for all `tic6x` builds selected in `config.gcc`. It indirectly drives generated files and late codegen through `config/c6x/t-c6x`. Failures here typically appear as compiler build errors, reload/register allocation problems, wrong ABI codegen, or assembler output mismatches rather than isolated unit-test failures.
