# Research: sources/gcc/gcc/config/bfin/bfin.h

## Purpose
This header is the main GCC target configuration contract for the Blackfin port. It defines frontend preprocessor builtins, driver specs, ABI rules, register files and classes, calling convention macros, addressing constraints, storage layout, and assembler emission hooks that the rest of the Blackfin backend relies on.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS()` defines CPU, silicon revision, workaround, FDPIC, multicore, and memory-model predefines based on `bfin_cpu_type`, `bfin_si_revision`, and target flags.
- Driver/linker spec macros such as `DRIVER_SELF_SPECS`, `ASM_SPEC`, `LINK_SPEC`, and `LINK_GCC_C_SEQUENCE_SPEC` shape command-line translation.
- ABI register macros define stack/frame/arg/static-chain/PIC registers, trampoline size, and elimination pairs.
- `enum reg_class` and `REG_CLASS_CONTENTS` define the allocator-visible register class lattice for data, pointer, DAG, accumulator, loop, and prologue-only registers.
- `typedef struct { int words; int nregs; int *arg_regs; int call_cookie; } CUMULATIVE_ARGS;` carries argument-assignment state through call lowering.
- `typedef enum { SUBROUTINE, INTERRUPT_HANDLER, EXCPT_HANDLER, NMI_HANDLER } e_funkind;` encodes function kinds relevant to the Blackfin ABI.
- `struct bfin_cpu { const char *name; bfin_cpu_t type; int si_revision; unsigned int workarounds; };` ties user-visible CPU names to backend CPU metadata.

## Control Flow
- Compilation starts by including this header through target configuration and using its macros to register backend behavior with generic GCC code.
- Preprocessing paths consult `TARGET_CPU_CPP_BUILTINS()` to emit architecture and workaround macros before parsing user code.
- Driver invocation uses the spec macros to derive assembler/linker arguments from options like FDPIC, shared-library, and floating-point modes.
- During RTL expansion and reload, generic GCC queries register-elimination, register-class, argument-passing, PIC, and mode-promotion macros defined here.
- During final assembly, printing and section-selection macros route through target helpers such as `print_operand`, `print_address_operand`, and `default_elf_asm_named_section`.

## Dependencies
- Includes `config/bfin/bfin-opts.h` for CPU and option enums.
- References helper functions implemented elsewhere in the Blackfin backend, including `bfin_local_alignment`, `bfin_initial_elimination_offset`, `bfin_hard_regno_rename_ok`, `function_arg_regno_p`, `init_cumulative_args`, `bfin_return_addr_rtx`, `print_operand`, and `print_address_operand`.
- Uses GCC core RTL/tree hooks and macros such as `gen_rtx_REG`, `default_elf_asm_named_section`, `symbolic_reference_mentioned_p`, and `hook_bool_mode_true`.

## Integration Points
- Included by Blackfin subtarget headers like `elf.h`, `linux.h`, `uclinux.h`, and `rtems.h`, which override subsets of these defaults.
- Supplies macros consumed by Blackfin machine descriptions and implementation files for reload, calling convention, profiling, and assembly printing.
- Exposes `bfin_cpus[]` and `bfin_library_id_string` as shared backend metadata used by option parsing and runtime selection logic.

## Risks
- This file is macro-dense and acts as a single point of truth for ABI behavior; small edits can silently change calling convention, PIC handling, or register allocation semantics.
- Several declarations depend on out-of-line helpers; mismatches between the macro contract and helper implementations can produce miscompiles rather than immediate build failures.
- Register-class definitions are intricate and sensitive to ordering and contents; changes can destabilize reload or constraint satisfaction.
- Driver specs encode many option interactions inline, making it easy to introduce incompatible command-line rewrites.

## Test/Build Signals
- Successful Blackfin backend builds require all referenced helper symbols and register enums to stay in sync with this header.
- ABI-sensitive regression tests would exercise argument passing, return values, frame elimination, profiling prologues, PIC/FDPIC codegen, and assembler output formatting.
- Option-driven tests should verify emitted preprocessor macros and linker/assembler specs across CPU variants, shared-library modes, multicore options, and workaround flags.
