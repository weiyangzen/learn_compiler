# Research: sources/gcc/gcc/config/mn10300/mn10300-protos.h

## Purpose

`mn10300-protos.h` is the public declaration surface for the MN10300 backend implementation. It exposes the helper functions that machine descriptions, headers, and generic GCC code need to reference without pulling in `mn10300.cc` directly.

## Important APIs and Data Structures

The header groups prototypes into two categories.

When `RTX_CODE` is available, it exposes RTL-facing helpers:

- PIC and addressing: `mn10300_legitimize_pic_address`, `mn10300_legitimate_pic_operand_p`, `mn10300_legitimize_reload_address`
- calling convention and register helpers: `mn10300_function_value_regno_p`, `mn10300_get_live_callee_saved_regs`
- assembly formatting: `mn10300_output_add`, `mn10300_print_operand`, `mn10300_print_operand_address`, `mn10300_print_reg_list`
- condition codes and pattern helpers: `mn10300_select_cc_mode`, `mn10300_store_multiple_regs`, `mn10300_symbolic_operand`, `mn10300_split_cbranch`, `mn10300_split_and_operand_count`, `mn10300_match_ccmode`

Outside the `RTX_CODE` guard, it exposes more generic backend hooks:

- `mn10300_regno_in_class_p`
- `mn10300_can_use_rets_insn`
- `mn10300_can_use_retf_insn`
- `mn10300_expand_prologue`
- `mn10300_expand_epilogue`
- `mn10300_initial_offset`
- `mn10300_frame_size`

There are no new structures in this file; its job is to publish function contracts.

## Control Flow

This file shapes control flow indirectly:

1. Headers like `mn10300.h` reference these declarations through macros such as `PRINT_OPERAND`, `SELECT_CC_MODE`, and `INITIAL_ELIMINATION_OFFSET`.
2. Machine-description patterns in `mn10300.md` can call the declared helpers from predicates, output templates, and splitters.
3. Generic GCC code can invoke exported functions through macro or hook indirection without needing implementation visibility.

## Dependencies

- Depends on GCC types such as `rtx`, `machine_mode`, and `FILE`.
- Depends on `mn10300.cc` to provide matching implementations.
- Coupled to `mn10300.h`, which turns several prototypes into macro hook targets.

## Integration Points

- Bridges the implementation in `mn10300.cc` to the declarative machinery in `mn10300.h` and `mn10300.md`.
- Separates functions that need full RTL type visibility from ones that can be declared more generally.
- Supports assembler output, frame expansion, CC selection, and PIC handling across the backend.

## Risks

- Prototype drift here can create subtle C++ signature mismatches, especially because many functions use GCC-specific types like `machine_mode`, `rtx`, and `const function_arg_info &` elsewhere in the backend.
- The `RTX_CODE` guard means include order matters; consumers that expect the RTL-visible declarations must include this header in an environment where the relevant types are available.

## Test/Build Signals

- Compilation is the main signal: missing or mismatched declarations here typically surface as build breaks in `mn10300.cc` or `mn10300.md`-generated code.
- Because the declarations span PIC, prologue/epilogue, branch splitting, and operand printing, backend self-tests across those areas help validate that the published interface still matches behavior.
