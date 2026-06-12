# Research: sources/gcc/gcc/config/moxie/moxie.h

## Purpose
Defines the core GCC target description for the Moxie backend. This header establishes object-file specs, ABI-facing type sizes, register layout, calling convention macros, stack/frame model, addressability rules, alignment policy, and target preprocessor builtins.

## Important APIs/data structures
- Target specs: `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `LINK_SPEC`, `ASM_SPEC`.
- Register model: `REGISTER_NAMES`, `MOXIE_*` register numbers, `FIRST_PSEUDO_REGISTER`.
- Register classes: `enum reg_class`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`.
- Calling convention state: `CUMULATIVE_ARGS`, `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `REG_PARM_STACK_SPACE`.
- Frame/elimination hooks: `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `INCOMING_RETURN_ADDR_RTX`, `EH_RETURN_*`.
- Addressing and layout macros: `BASE_REG_CLASS`, `REGNO_OK_FOR_BASE_P`, `MOVE_MAX`, `CASE_VECTOR_MODE`, `DATA_ALIGNMENT`, `STRICT_ALIGNMENT`.

## Control flow
- Driver and assembler flow is configured declaratively through the `*_SPEC` macros: startup objects, end objects, libc linkage, endianness flags, and shared/static linking behavior are selected before compilation reaches RTL generation.
- Argument passing starts with `INIT_CUMULATIVE_ARGS`, which seeds the first argument register as `MOXIE_R0`; later GCC hooks consult `FUNCTION_ARG_REGNO_P` and stack-area macros to split register and stack passing.
- Frame elimination routes through `moxie_initial_elimination_offset` via `INITIAL_ELIMINATION_OFFSET`, so generated prologues/epilogues depend on backend code outside this header.
- Exception return support routes handler/data placement through `EH_RETURN_DATA_REGNO` and `EH_RETURN_HANDLER_RTX`, fixing which hard registers and frame slots GCC should use.

## Dependencies
- Relies on GCC target macro conventions and RTL constructors like `gen_frame_mem` and `plus_constant`.
- Assumes backend implementation of `moxie_initial_elimination_offset`.
- Uses `TARGET_LITTLE_ENDIAN` even though the controlling option definitions live elsewhere.

## Integration points
- Consumed by the Moxie backend implementation and GCC generic code during option handling, register allocation, ABI lowering, prologue/epilogue generation, and assembly emission.
- Pairs with OS overlays like `moxiebox.h`, `rtems.h`, and `uclinux.h`, which override a subset of these defaults.
- Exposes CPU/OS preprocessor defines through `TARGET_CPU_CPP_BUILTINS`.

## Risks
- Several behaviors are hard-coded in macros, so ABI drift is easy if implementation code changes without matching macro updates.
- `REGNO_OK_FOR_INDEX_P` expands to `MOXIE_FP`, which effectively encodes a truthy constant rather than testing `NUM`; this looks intentional only if index registers are effectively unsupported, but it is easy to misread.
- The header assumes strict alignment and 32-bit word semantics broadly; mismatches with assembler/linker expectations would surface late.

## Test/build signals
- Useful signals are successful assembly/link of startup/end objects from the declared specs and correct endianness flag propagation (`-EB`/`-EL`).
- ABI-sensitive tests should cover register argument passing, stack offsets, exception return, and frame elimination.
- Preprocessor tests should confirm `__MOXIE_LITTLE_ENDIAN__` vs `__MOXIE_BIG_ENDIAN__` and standard `moxie` defines.
