# Research: sources/gcc/gcc/config/gcn/gcn.h

## Purpose
This header is the core target description for GCC's AMD GCN backend. It defines the device catalog interface, preprocessor builtins, ABI and storage-layout rules, register numbering, register classes, address spaces, calling convention state, and backend-facing macros that other GCN target sources rely on during parsing, RTL expansion, register allocation, and assembly emission.

## Important APIs/Data Structures
- `struct gcn_device_def` and external `gcn_devices[]`: per-architecture metadata including processor id, spellings, ISA generation, HSACO defaults, VGPR limits, generic-version marker, and architecture family string.
- `TARGET_CPU_CPP_BUILTINS()`: emits `__AMDGPU__`, ISA-family macros such as `__GCN5__`, architecture-name macros derived from `gcn_devices[gcn_arch]`, and string-valued builtins for target id and processor name.
- Register-number macros: SGPR, VGPR, AVGPR, special registers, pseudo-register boundaries, parameter-register windows, and predicates such as `SGPR_REGNO_P`, `VGPR_REGNO_P`, `FUNCTION_ARG_REGNO_P`.
- Register-allocation tables: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `enum reg_class`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, and base/index class hooks.
- Address-space model: `enum gcn_address_spaces`, `REGISTER_TARGET_PRAGMAS()`, `DEFAULT_ADDR_SPACE`, and predicates like `AS_FLAT_P`, `AS_GLOBAL_P`, `AS_ANY_DS_P`.
- Calling-convention state: `struct gcn_kernel_args`, `typedef gcn_args CUMULATIVE_ARGS`, `INIT_CUMULATIVE_ARGS`, and `struct machine_function`.
- Builtin enumeration: `enum gcn_builtin_codes` generated from `gcn-builtins.def`.

## Control Flow
Most logic is declarative. GCC includes this header while building target hooks and generated code, then expands the macros at specific compilation phases:
- Front-end preprocessing calls `TARGET_CPU_CPP_BUILTINS()` to define architecture macros based on `gcn_arch` and `gcn_devices`.
- Target option handling uses `OPTION_DEFAULT_SPECS` to inject configured `-march` and `-mtune` defaults when command-line overrides are absent.
- RTL and reload code consult register-number predicates, register classes, elimination rules, and address-space predicates while validating operands and assigning registers.
- Argument setup calls `gcn_init_cumulative_args` through `INIT_CUMULATIVE_ARGS`.
- Backend code accesses `machine_function` to track kernel arguments, frame layout, reductions, and whether flat addressing is enabled.

## Dependencies
- Includes generated option definitions from `config/gcn/gcn-opts.h`.
- Refers to GCC core types and helpers not declared here, including `tree`, `machine_mode`, `rtx`, `cfun`, `crtl`, and target helper functions such as `gcn_regno_reg_class`, `gcn_mode_code_base_reg_class`, and `gcn_initial_elimination_offset`.
- Pulls builtin ids from `gcn-builtins.def`.
- Uses generated processor enums and HSACO attribute enums from other GCN target headers.

## Integration Points
- Consumed by the GCN backend implementation files to keep register numbering, ABI rules, and builtin numbering synchronized.
- Coupled to generated device metadata from `gcn-devices.def`; the builtin macro logic assumes `gcn_devices[gcn_arch]` entries are valid and family names are populated.
- Supplies target semantics used by libgcc, OpenMP/OpenACC offload support, assembler printing, and debug-frame generation.
- Address-space pragmas expose backend-specific spaces such as `__flat`, `__lds`, and `__global` to the C front end.

## Risks
- This file encodes many parallel tables and constants; any mismatch between register numbering, fixed/call-used arrays, and class bitmasks will cause subtle allocator or operand-validation bugs.
- `TARGET_CPU_CPP_BUILTINS()` allocates strings with `xmalloc` and assumes the selected `gcn_arch` maps to a supported family branch; unsupported additions can hit `gcc_unreachable()`.
- `DEFAULT_ADDR_SPACE` depends on `cfun->machine->use_flat_addressing`, so initialization-order mistakes elsewhere can alter memory-space lowering.
- Comments note intentional asymmetries, such as `UNITS_PER_WORD` changing under `IN_LIBGCC2`; cross-file assumptions about word size can regress helper generation.

## Test/Build Signals
- `STATIC_ASSERT` checks validate SGPR/VGPR/AVGPR counts at compile time.
- The builtin-code enum and device-driven macros are generated-time coupling points; build failures would surface quickly if `gcn-builtins.def` or `gcn-devices.def` drifted.
- Backend bring-up or regression tests would mainly observe this file indirectly through preprocessing macros, calling convention behavior, register allocation, and address-space code generation.
