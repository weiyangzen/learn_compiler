# Research: sources/gcc/gcc/config/mmix/mmix.h

## Purpose

`mmix.h` is the declarative target description for GCC's MMIX backend. It defines the MMIX ABI model, hard-register numbering, register classes, stack/frame conventions, section and assembler syntax hooks, debugger mappings, and numerous macro-based entry points that GCC consults while lowering RTL for this target.

## Important APIs and Data Structures

The central data structure is:

- `struct machine_function`: shared with `mmix.md` and implemented in `mmix.cc`; it stores landing-pad presence, the highest saved stack register, and prologue state.

Key API surfaces are macro-based:

- ABI and register layout:
  - argument/return registers such as `MMIX_FIRST_ARG_REGNUM`, `MMIX_RETURN_VALUE_REGNUM`, `MMIX_STRUCT_VALUE_REGNUM`
  - exception registers like `MMIX_EH_RETURN_DATA_REGNO_START` and `MMIX_EH_RETURN_STACKADJ_REGNUM`
  - `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`
- register allocation and legality:
  - `REG_ALLOC_ORDER`, `REGNO_REG_CLASS`, `REGNO_OK_FOR_BASE_P`, `SECONDARY_*_RELOAD_CLASS`
  - `INCOMING_REGNO`, `OUTGOING_REGNO`, `LOCAL_REGNO`
- frame and calling convention:
  - `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `ACCUMULATE_OUTGOING_ARGS`
  - `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `RETURN_ADDR_RTX`, `EH_RETURN_*`
- assembly/object format:
  - `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `ASM_OUTPUT_*` families
  - label, weak, common/local data, skip, align, and dispatch-table output hooks
- target behavior:
  - `SELECT_CC_MODE`, `REVERSIBLE_CC_MODE`, `LOAD_EXTEND_OP`, `CASE_VECTOR_MODE`
  - DWARF/debugger mappings such as `DWARF_FRAME_RETURN_COLUMN` and `DEBUGGER_REGNO`

The file also defines the MMIX-specific cumulative-arguments state:

- `typedef struct { int regs; int lib; } CUMULATIVE_ARGS;`

This lets the backend distinguish ordinary calls from libcalls and track how many argument registers have been consumed.

## Control Flow

`mmix.h` does not execute logic itself, but it shapes backend control flow by telling generic GCC code which hooks and helpers to call:

1. Driver and preprocessing logic use `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `TARGET_CPU_CPP_BUILTINS`, and `TARGET_DEFAULT`.
2. RTL expansion consults register definitions, register classes, and argument macros to choose registers, frame eliminations, and return mechanisms.
3. Function entry/exit code uses `INIT_EXPANDERS`, frame macros, EH macros, and `EPILOGUE_USES` to coordinate with `mmix.cc`.
4. Final emission routes nearly every assembly-facing operation through MMIX-specific helpers such as `mmix_asm_output_labelref`, `mmix_asm_output_ascii`, and operand printers.
5. Debug/unwind generation relies on the custom register mapping and return-column decisions embedded here.

In effect, this header is the contract that causes generic GCC infrastructure to enter MMIX-specific code paths.

## Dependencies

`mmix.h` depends on GCC's target macro framework and on implementation functions supplied by `mmix.cc`. Examples include:

- frame helpers like `mmix_dynamic_chain_address`, `mmix_initial_elimination_offset`
- EH helpers like `mmix_eh_return_data_regno`
- assembly helpers like `mmix_asm_output_label`, `mmix_output_quoted_string`
- CC and cost helpers like `mmix_select_cc_mode`, `mmix_reversible_cc_mode`

It also assumes generated register constants from the MMIX machine description, such as `MMIX_rJ_REGNUM`.

## Integration Points

- `mmix.cc` implements most nontrivial workers referenced by this header.
- `mmix.md` consumes register numbers, `machine_function`, and helper macros during instruction pattern generation.
- GCC generic subsystems use this header directly for argument passing, register allocation, reload behavior, unwind info, constant emission, and section switching.
- The assembler/linker interface is shaped here through MMIXAL-compatible syntax decisions mixed with ELF-oriented features like weak symbols and hidden visibility helpers.

## Risks

- The backend mixes two ABIs, MMIXware and GNU, with many register-number macros branching on `TARGET_ABI_GNU`. A mismatch between those macros and `mmix.cc` output-time renumbering would be subtle and severe.
- Comments call out several incomplete areas, including multi-register value support and the inability to describe the register stack fully in DWARF.
- The target uses unusual endianness settings: little-endian bit fields but big-endian bytes/words. Any consumer assuming a more conventional 64-bit target layout could mis-handle aggregates or subregs.
- Many assembly-output macros bypass generic defaults; syntax drift against the assembler or linker would surface here first.

## Test/Build Signals

- GCC build-time consistency checks in this file, such as the register-definition `#error` guards, catch some ABI configuration mistakes early.
- Successful target generation requires `mmix.cc` to provide every referenced helper with matching signatures.
- Because this header defines the register file, calling convention, frame layout, and assembler syntax, failures can appear in many test classes: ABI, unwind, debug, varargs, switch lowering, and assembly syntax tests.
- The explicit `DWARF2_DEBUGGING_INFO` and custom `DEBUGGER_REGNO` mapping make debugger/unwind tests particularly relevant.
