# Research: sources/gcc/gcc/config/m32r/m32r-protos.h

## Purpose
Declares M32R backend entry points that cannot live in `m32r.h` because of include/dependency constraints. It is the public prototype surface between the target backend, machine description files, and generic GCC code.

## Important APIs/Data Structures
- Initialization and frame APIs: `m32r_init`, `m32r_init_expanders`, `m32r_compute_frame_size`, `m32r_expand_prologue`, `m32r_expand_epilogue`, `direct_return`.
- PIC and symbol APIs: `m32r_load_pic_register`, `m32r_legitimate_pic_operand_p`, `m32r_legitimize_pic_address`, `m32r_function_symbol`, `m32r_return_addr`.
- Function classification: `m32r_compute_function_type`.
- RTL helpers under `#ifdef RTX_CODE`: `gen_compare`, `gen_cond_store`, `gen_split_move_double`, `m32r_output_block_move`, `m32r_expand_block_move`, `emit_cond_move`, `m32r_initialize_trampoline`, `m32r_hard_regno_rename_ok`.
- Predicate hooks under `#ifdef HAVE_MACHINE_MODES`: `call_operand`, `small_data_operand`, `addr24_operand`, `addr32_operand`, `call26_operand`, `memreg_operand`, `small_insn_p`.

## Control Flow
This file contributes no control flow directly. Its role is to bind call sites in `.md` files and backend code to implementations in `m32r.cc`.

## Dependencies
- Depends on GCC types like `tree`, `rtx`, `machine_mode`, and `poly_int64`.
- `#ifdef RTX_CODE` and `#ifdef HAVE_MACHINE_MODES` gate declarations based on inclusion context.

## Integration Points
- Included by machine description generated code and other target files needing M32R backend services.
- Mirrors the implementation surface in `m32r.cc`.
- The function list exposes where the backend participates in prologue/epilogue expansion, address legitimacy, block moves, and predicate evaluation.

## Risks
- Prototype drift is the main maintenance risk: if signatures in `m32r.cc` change without synchronizing this header, the backend can fail to compile or mis-declare target hooks.
- The split conditional declarations make include ordering important.

## Test/Build Signals
- Primary signal is clean compilation of `m32r.cc` and generated machine-description users.
- Regressions typically appear as compile-time type/signature errors rather than runtime failures.
