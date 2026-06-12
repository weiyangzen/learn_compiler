# Research: sources/gcc/gcc/config/v850/v850-protos.h

## Purpose
This header provides the cross-file interface for V850 backend helpers implemented outside `v850.h`. It gathers prologue/epilogue, frame, compare, move, data-placement, pragma, and interrupt-related declarations needed by machine descriptions and other target code.

## Important APIs/Data Structures
- Core frame and expansion entry points include `expand_prologue`, `expand_epilogue`, `compute_register_save_size`, `compute_frame_size`, `v850_init_expanders`, and `v850_return_addr`.
- Instruction/text helpers include `output_move_single`, `construct_save_jarl`, `construct_restore_jr`, `construct_dispose_instruction`, `construct_prepare_instruction`, `v850_adjust_insn_length`, `v850_gen_movdi`, `v850_gen_compare`, `v850_gen_float_compare`, and `v850_select_cc_mode`.
- Tree-facing ABI/data helpers include `v850_interrupt_function_p`, `v850_output_aligned_bss`, `v850_output_common`, `v850_output_local`, and `v850_get_data_area`.
- Frontend pragma hooks declared here are `ghs_pragma_section`, `ghs_pragma_interrupt`, `ghs_pragma_starttda`, `ghs_pragma_startsda`, `ghs_pragma_startzda`, `ghs_pragma_endtda`, `ghs_pragma_endsda`, and `ghs_pragma_endzda`.
- The declarations are conditionally compiled under `RTX_CODE`, `HAVE_MACHINE_MODES`, and `TREE_CODE` to reduce dependency issues.

## Control Flow
There is no runtime logic. The header’s compile-time control flow is conditional declaration exposure based on which GCC internal type macros are available in the current inclusion context.

## Dependencies
- Depends on GCC internal types such as `rtx`, `rtx_insn`, `tree`, `machine_mode`, `poly_int64`, and `v850_data_area`.
- Exists specifically because some declarations “cannot exist in `v850.h` due to dependency complications,” so it is part of the backend’s include-graph management strategy.
- Matches implementations spread across V850 backend source files, including the pragma handlers in `v850-c.cc`.

## Integration Points
- Machine descriptions and backend C++ code consume these declarations to call into V850 helpers.
- The header bridges frontend pragma support and backend code generation under one target-specific interface.
- Conditional exposure means include context matters; this is a deliberate integration technique to avoid excessive header coupling.

## Risks
- Prototype drift across backend files is the main maintenance risk.
- Because the file exists to avoid dependency problems, changing includes or moving declarations back into `v850.h` could reintroduce cyclic or heavy dependencies.
- The mixture of frontend and backend hooks increases the chance of unrelated changes colliding in one interface header.

## Test/Build Signals
- Successful compilation of V850 backend units is the first signal.
- Tests that exercise prologue/epilogue generation, compare lowering, small-data placement, interrupt detection, and GHS pragmas indirectly validate the declarations here.
