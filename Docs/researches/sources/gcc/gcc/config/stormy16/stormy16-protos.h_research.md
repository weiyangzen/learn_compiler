# Research: sources/gcc/gcc/config/stormy16/stormy16-protos.h

## Purpose
This header centralizes exported declarations for the Xstormy16 backend implementation. It is the interface contract between `stormy16.cc`, the machine description, and any other target-support code that needs backend entry points without pulling in the full implementation.

## Important APIs/Data Structures
- `struct xstormy16_stack_layout xstormy16_compute_stack_layout (void);` exposes the backend’s computed frame description.
- Prologue/epilogue and frame-elimination hooks are declared through `xstormy16_expand_prologue`, `xstormy16_expand_epilogue`, and `xstormy16_initial_elimination_offset`.
- Control-flow helpers include `xstormy16_emit_cbranch`, `xstormy16_output_cbranch_hi`, `xstormy16_output_cbranch_si`, `xstormy16_split_cbranch`, and `xstormy16_expand_casesi`.
- Data movement and ALU helpers include `xstormy16_split_move`, `xstormy16_expand_move`, `xstormy16_expand_arith`, `xstormy16_output_shift`, `xstormy16_expand_iorqi3`, and `xstormy16_expand_andqi3`.
- ABI and addressing helpers include `xstormy16_push_rounding`, `short_memory_operand`, `nonimmediate_nonstack_operand`, `xstormy16_secondary_reload_class`, and `xstormy16_legitimate_address_p`.
- Optional declarations are gated on `TREE_CODE`, `RTX_CODE`, and `HAVE_MACHINE_MODES` so the header can be included from multiple compilation contexts.

## Control Flow
There is no executable logic here. The control flow is compile-time interface selection: tree-related prototypes appear only in tree-aware compilation units, RTL-related prototypes only where RTL types exist, and machine-mode-sensitive helpers only where both modes and RTL are available.

## Dependencies
- Includes `tree.h` for `ERROR_MARK`.
- Depends on GCC core types such as `tree`, `rtx`, `rtx_insn`, `machine_mode`, `poly_int64`, and `enum reg_class`.
- The declarations mirror symbols implemented in `stormy16.cc`; accuracy must be kept in sync manually.

## Integration Points
- The machine description and target macros in `stormy16.h` rely on these declarations for backend helper calls.
- Conditional compilation makes the header safe for both frontend-facing and backend-only inclusion patterns.
- The default value `code_helper = ERROR_MARK` in `xstormy16_legitimate_address_p` shows direct integration with GCC’s address-validation protocol.

## Risks
- Prototype drift is the main risk. Any signature mismatch between this header and `stormy16.cc` would surface as compile errors or, worse, incorrect implicit assumptions in older code paths.
- The conditional declaration structure reduces include dependencies, but it also makes symbol visibility sensitive to include order and macro environment.

## Test/Build Signals
- Build-time type checking is the primary signal; this file has no runtime behavior.
- Backend regeneration or machine-description compilation would quickly expose missing or stale declarations.
- Tests that exercise prologue/epilogue expansion, branches, addressing, and builtin lowering indirectly validate that the declared entry points are correctly wired.
