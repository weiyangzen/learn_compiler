# Research: sources/gcc/gcc/config/frv/frv.h

## Purpose
This header is the primary GCC target description for the FR-V backend. It defines the driver specs, ABI defaults, data layout, register file model, calling convention, stack-frame bookkeeping contracts, assembler syntax, PIC behavior, scheduling/if-conversion hooks, and the builtin ID list that the rest of the FR-V backend consumes.

## Important APIs/data structures
- Driver and toolchain specs: `DRIVER_SELF_SPECS`, `ASM_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `TARGET_CPU_CPP_BUILTINS`.
- Architectural feature macros: `MASK_DEFAULT_*`, `TARGET_HAS_FPRS`, `NUM_GPRS`, `NUM_FPRS`, `NUM_ACCS`, `TARGET_MEDIA_REV1`, `TARGET_MEDIA_REV2`, `TARGET_FR500_FR550_BUILTINS`, `TARGET_FR405_BUILTINS`.
- Register model: `GPR_*`, `FPR_*`, `CC_*`, `CR_*`, `ACC_*`, `AP_FIRST`, `SPR_*`, `FIRST_PSEUDO_REGISTER`, plus predicates such as `GPR_P`, `FPR_P`, `CC_P`, `ACC_P`.
- Allocation metadata: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `enum reg_class`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `BASE_REG_CLASS`, `INDEX_REG_CLASS`.
- Stack/frame structures:
  - `frv_stack_regs_t` describes savable register ranges and their save strategy.
  - `frv_stack_t` records total frame size, outgoing arg area, register save plan, offsets, and per-register save mode.
- Calling convention hooks/macros: `FRV_NUM_ARG_REGS`, `CUMULATIVE_ARGS`, `INIT_CUMULATIVE_ARGS`, `INIT_CUMULATIVE_INCOMING_ARGS`, `FUNCTION_ARG_REGNO_P`, `RETURN_VALUE_REGNUM`, `FRV_STRUCT_VALUE_REGNUM`, `EH_RETURN_DATA_REGNO`, `RETURN_ADDR_RTX`, `INCOMING_RETURN_ADDR_RTX`.
- Assembler/output contracts: `REGISTER_NAMES`, `ASM_OUTPUT_*`, `GLOBAL_ASM_OP`, `ASM_OUTPUT_OPCODE`, `FINAL_PRESCAN_INSN`, `ASM_OUTPUT_ADDR_*`, `DWARF2_UNWIND_INFO`, `DEBUGGER_REGNO`.
- Optimization control hooks: `SELECT_CC_MODE`, `REVERSIBLE_CC_MODE`, `MAX_CONDITIONAL_EXECUTE`, `IFCVT_MODIFY_*`, `FIRST_CYCLE_MULTIPASS_SCHEDULING`, `FIRST_CYCLE_MULTIPASS_SCHEDULING_LOOKAHEAD`.
- Builtin registry: `enum frv_builtins` enumerates media, arithmetic, IACC, scan, and explicit memory access builtins.

## Control flow
This file is declarative rather than procedural. The effective control flow comes from GCC querying macros and target hooks during compilation:
- Driver invocation first expands the self specs and command specs, deciding PIC/FDPIC defaults, multilib selection, and assembler flags.
- Front ends then consume `TARGET_CPU_CPP_BUILTINS` to publish target macros derived from `frv_cpu_type`, issue rate, register counts, and feature flags.
- Middle-end lowering queries storage layout, endianness, register classes, and elimination macros when building RTL and stack frames.
- Prologue/epilogue code in backend implementation files relies on `frv_stack_t` conventions, argument-register ranges, exception-return register assignments, and elimination offsets defined here.
- Final assembly emission uses the assembler-output macros and opcode/insn prescan callbacks declared here.
- If-conversion and scheduling passes consult the FR-V-specific macros to decide whether branches can become conditionally executed instruction groups and how aggressively to reschedule VLIW packets.

## Dependencies
- Depends on GCC global target infrastructure for macro expansion and on FR-V backend implementation functions referenced by name, such as `frv_issue_rate`, `frv_class_max_nregs`, `frv_dynamic_chain_address`, `frv_return_addr_rtx`, `frv_initial_elimination_offset`, `frv_function_value_regno_p`, `frv_asm_output_opcode`, and the `frv_ifcvt_*` helpers.
- Assumes ELF/DWARF style output and GNU/FR-V assembler conventions such as `.p2alignl`, `.picptr`, `.ctors`, `.dtors`, and `.rofixup`.
- Couples to target option state like `frv_cpu_type`, `flag_pic`, `TARGET_FDPIC`, `TARGET_MEDIA`, `TARGET_DWORD`, and `g_switch_value`.

## Integration points
- Included by the generated target configuration path for FR-V and combined with subtarget overlays such as `linux.h`.
- Provides constants and contracts used by the machine description, reload/register allocation, prologue/epilogue generation, exception handling, DWARF unwind emission, and builtin expansion code.
- The builtin enum is an integration seam between front-end builtin registration and backend expansion patterns.
- PIC/FDPIC register assignments and section macros integrate with linker/startfile logic and any runtime trampoline support.

## Risks
- The file is highly central: changing register numbering, save conventions, or calling-convention macros would ripple across reload, unwind info, assembler patterns, and runtime ABI compatibility.
- Many behaviors are encoded as macros, so incorrect edits fail late and diffusely rather than at a single call site.
- FDPIC/PIC selection logic in `DRIVER_SELF_SPECS` is dense and easy to regress, especially around implied `-fPIE`, inline-PLT decisions, and `-mgprel-ro`.
- The file defines many backend callbacks by convention only; mismatches with implementation files would compile poorly or miscompile subtly.
- The builtin enum is append-sensitive for any code that assumes stable numbering.

## Test/build signals
- Strong signals would come from successful FR-V GCC configuration/builds, assembly generation for PIC/FDPIC and non-PIC modes, and backend tests covering prologue/epilogue, DWARF unwind, conditional execution, and builtins.
- Because this header wires many target hooks indirectly, regressions are likely to surface as compile-time macro errors, assembler syntax failures, or ABI mismatches in target tests rather than unit-test style failures.
