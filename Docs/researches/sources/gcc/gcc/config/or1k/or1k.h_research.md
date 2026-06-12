# Research: sources/gcc/gcc/config/or1k/or1k.h

## Purpose
This header defines the OpenRISC target contract for GCC: target predefines, data layout, register numbering, register classes, stack conventions, addressing rules, calling-convention macros, assembler formatting, exception/unwind settings, and the hooks that connect generic GCC machinery to OR1K-specific helpers.

## Important APIs/data structures
- Preprocessor and code-model macros: `TARGET_CPU_CPP_BUILTINS`, `TARGET_CMODEL_SMALL`, `TARGET_CMODEL_LARGE`.
- Register architecture definitions: `FIRST_PSEUDO_REGISTER`, `HW_TO_GCC_REGNO`, `GCC_TO_HW_REGNO`, `REGISTER_NAMES`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`.
- Register-class model: `enum reg_class`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `BASE_REG_CLASS`, `INDEX_REG_CLASS`.
- Frame/call ABI macros: `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `ACCUMULATE_OUTGOING_ARGS`, `FUNCTION_ARG_REGNO_P`, `STACK_GROWS_DOWNWARD`, `FRAME_GROWS_DOWNWARD`.
- Target hook adapters: `INITIAL_FRAME_ADDRESS_RTX`, `DYNAMIC_CHAIN_ADDRESS`, `RETURN_ADDR_RTX`, `PROFILE_HOOK`.
- EH/DWARF definitions: `DWARF2_DEBUGGING_INFO`, `DWARF_FRAME_RETURN_COLUMN`, `EH_RETURN_*`, `ASM_PREFERRED_EH_DATA_FORMAT`.

## Control flow
The file is declarative. GCC includes it while constructing the OR1K backend configuration, then expands its macros throughout reload, register allocation, prologue/epilogue generation, operand printing, and exception metadata creation. Several macros redirect runtime decisions into `or1k.cc`, especially frame elimination, profiling, and unwind address helpers.

## Dependencies
- Includes `config/or1k/or1k-opts.h` for target option enums such as code model selection.
- Depends on constants and helper functions implemented in `or1k.cc`, including frame and profiling support declared in `or1k-protos.h`.
- Expects GCC core infrastructure to interpret its macros for register allocation, stack layout, DWARF, and assembler emission.

## Integration points
- Shapes how `or1k.cc` is interpreted by GCC: the helper functions there are called because macros here wire them into the generic backend.
- Supplies the ABI contract consumed by OR1K machine-description patterns and generated code.
- The PIC register and EH return register definitions must match code emitted by `or1k.cc` and the OR1K `.md` patterns.
- `rtems.h` and other subtarget headers layer OS-specific overrides on top of this base target configuration.

## Risks
- Register remapping for r16-r31 is nontrivial and exists specifically to improve call-saved pairing behavior; accidental edits can silently break ABI/debugger mappings.
- Frame and argument macros assume the exact stack shape described in comments. Any mismatch with `or1k.cc` prologue/epilogue code would cause unwind and call-frame corruption.
- `PIC_OFFSET_TABLE_REGNUM` uses a workaround for cost estimation when the pseudo PIC register is uninitialized; this kind of macro workaround is brittle if generic GCC behavior changes.

## Test/build signals
- Signals include successful backend compilation plus stable OR1K register allocation, stack frame generation, and debug register numbering.
- ABI-sensitive tests would cover argument passing, large-return behavior, sibling calls, EH return data registers, and DWARF unwind column expectations.
