# Research: sources/gcc/gcc/config/arc/arc.h

## Purpose
`arc.h` is the central GCC target header for Synopsys ARC. It defines driver specs, ABI defaults, register layout, calling convention rules, addressing legality, assembler formatting, debug hooks, PIC behavior, and feature-detection macros that the ARC backend uses across parsing, RTL expansion, register allocation, and final assembly emission.

## Important APIs/data structures
- Driver and preprocessor hooks include `TARGET_CPU_CPP_BUILTINS()`, `CPP_SPEC`, `CC1_SPEC`, `ASM_SPEC`, `OPTION_DEFAULT_SPECS`, and `DRIVER_SELF_SPECS`.
- The header exposes the assembler-spec callback `arc_cpu_to_as (int argc, const char **argv)`.
- ARC feature selection is encoded through macros such as `TARGET_ARC600`, `TARGET_ARC700`, `TARGET_EM`, `TARGET_HS`, `TARGET_V2`, `TARGET_MPY`, `TARGET_PLUS_DMPY`, and FPU predicates like `TARGET_HARD_FLOAT`.
- Register modeling is defined by `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `enum reg_class`, `REG_CLASS_CONTENTS`, and `arc_regno_reg_class[]`.
- Calling convention and frame layout are expressed through `STACK_POINTER_REGNUM`, `FRAME_POINTER_REGNUM`, `ARG_POINTER_REGNUM`, `RETURN_ADDR_REGNUM`, `CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `PASS_IN_REG_P`, `ELIMINABLE_REGS`, and `INITIAL_ELIMINATION_OFFSET`.
- Addressing and legality helpers include `REGNO_OK_FOR_BASE_P`, `CONSTANT_ADDRESS_P`, `RTX_OK_FOR_BASE_P`, `LEGITIMIZE_RELOAD_ADDRESS`, and `arc_legitimize_reload_address`.
- Final output and debugging hooks include `ASM_OUTPUT_*` macros, `PRINT_OPERAND`, `PRINT_OPERAND_ADDRESS`, `DEBUGGER_REGNO`, `DWARF_FRAME_REGNUM`, and `DWARF2_FRAME_REG_OUT`.
- Function personality and attributes are modeled via `enum arc_function_type` plus predicates such as `ARC_INTERRUPT_P`, `ARC_FAST_INTERRUPT_P`, `ARC_NORMAL_P`, and `ARC_NAKED_P`.

## Control flow
- GCC driver processing consults the spec macros first, including default CPU/FPU injection and option normalization for legacy flags like `-mARC700` or `-mA7`.
- Front-end and middle-end lowering rely on the type, layout, and calling-convention macros to decide promotion, alignment, argument passing, return registers, and stack growth.
- Reload and register allocation consult the register-class tables and address predicates to decide which hard registers and addressing forms are legal.
- Later RTL and final emission use ARC-specific hooks for operand printing, label formatting, jump-table encoding, section placement, exception/DWARF register mapping, and PIC/EH formatting.
- Feature macros derived from `arc_selected_cpu`, `arc_mpy_option`, `arc_fpu_build`, and tuning state gate many backend patterns indirectly by making predicates visible in the machine description.

## Dependencies
- Depends on GCC core target infrastructure macros and RTL/tree helpers from the wider backend environment, not on standalone C code.
- References ARC backend globals and functions that must exist elsewhere, including `arc_selected_cpu`, `arc_adjust_reg_alloc_order`, `arc_return_addr_rtx`, `arc_epilogue_uses`, `arc_eh_uses`, `arc_initial_elimination_offset`, `arc_select_cc_mode`, `arc_label_align`, `arc_print_operand`, `arc_print_operand_address`, `arc_compare_op0`, and `arc_compare_op1`.
- Assumes CPU descriptors such as `arc_cpu_t`, architecture IDs such as `BASE_ARCH_*`, and flags such as `FL_*` are defined in ARC backend sources.

## Integration points
- Included by ARC target compilation units through GCC's `tm.h` machinery, making it the contract layer between generic GCC code and ARC-specific code generation.
- Integrates with `driver-arc.cc` through `arc_cpu_to_as`.
- Integrates with ELF/Linux subtarget headers by leaving override points like `SUBTARGET_CPP_SPEC`, `SUBTARGET_EXTRA_SPECS`, `DRIVER_ENDIAN_SELF_SPECS`, and defaults for thread-pointer and addressing behavior.
- Builtins, prologue/epilogue code, and machine descriptions depend on the register numbers, feature macros, and calling-convention definitions here matching the rest of the ARC backend.

## Risks
- This file is macro-dense; changing one default can silently affect multiple phases of compilation.
- Register numbering is tightly coupled to DWARF mappings, frame elimination, and assembler names, so off-by-one mistakes would break debugging or generated code.
- Feature macros derive from mutable backend state such as selected CPU and tuning level; mismatches with CPU tables or machine descriptions can miscompile instructions or enable unsupported patterns.
- PIC and small-data share register assumptions (`PIC_OFFSET_TABLE_REGNUM` and `SDATA_BASE_REGNUM` both use register 26), so ABI changes here are high risk.

## Test/build signals
- This header has no executable logic by itself; correctness is signaled by successful ARC backend compilation and by target tests covering calling convention, register allocation, DWARF unwinding, PIC, branch tables, interrupt attributes, and feature-gated instructions.
- The density of `extern` declarations and target macros implies that backend build breakage will appear quickly if a referenced ARC hook or global stops matching the contract declared here.
