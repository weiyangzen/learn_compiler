# Research: sources/gcc/gcc/config/pru/pru.h

## Purpose
Defines the PRU target configuration layer: driver specs, ABI properties, register layout, register classes, calling convention macros, addressing rules, and assembler/section formatting macros consumed by the generic GCC backend.

## Important APIs/data structures
- Driver and linker specs such as `DRIVER_SELF_SPECS`, `CPP_SPEC`, `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC`.
- Register metadata: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `REGISTER_NAMES`, and `OVERLAPPING_REGISTER_NAMES`.
- `enum reg_class` plus `REG_CLASS_CONTENTS` and `REGNO_REG_CLASS`.
- Calling-convention helpers like `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `RETURN_ADDR_RTX`, `ELIMINABLE_REGS`, and `INITIAL_ELIMINATION_OFFSET`.

## Control flow
There is no runtime algorithm here; the file supplies compile-time policies that steer generic GCC passes. During parsing and RTL expansion, these macros decide data layout, valid hard regs, stack shape, argument passing, address formation, asm emission, and constructor/destructor section selection.

## Dependencies
Includes `config/pru/pru-opts.h` and relies on GCC target macro conventions. Many macros delegate into functions implemented in `pru.cc`, such as return-address handling, elimination offsets, register predicates, asm constructors/destructors, and address legality checks.

## Integration points
`pru.h` is the declarative side of the PRU port. GCC core includes it when building the target, and `pru.cc` supplies the function bodies behind the hooks referenced here. Section, register, and calling-convention definitions must remain consistent with PRU machine descriptions and the external PRU ABI.

## Risks
Most content is macro-driven and duplicated in effect across GCC subsystems, so a small inconsistency can corrupt reload, unwind info, or asm output. The overlapping 8-bit/16-bit/32-bit register naming model is easy to desynchronize from the backend implementation.

## Test/build signals
Problems usually appear as compile-time backend assertion failures, invalid register allocation, broken prologue/epilogue generation, or assembler syntax mismatches. Since there is no local executable logic, confidence comes from PRU target regression tests and successful bootstrap/configure use.
