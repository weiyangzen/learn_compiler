# Research: sources/gcc/gcc/config/rl78/rl78-protos.h

## Purpose
This header centralizes the non-static RL78 backend function prototypes shared across source files and machine descriptions.

## Important APIs/Data Structures
- Code-generation and expander entry points: `rl78_addsi3_internal`, `rl78_expand_compare`, `rl78_expand_movsi`, `rl78_split_movsi`, `rl78_split_movdi`, `rl78_expand_prologue`, `rl78_expand_epilogue`, `rl78_expand_eh_epilogue`.
- Address-space and legality helpers: `rl78_far_p`, `rl78_hl_b_c_addr_p`, `rl78_as_legitimate_address`, `rl78_legitimize_reload_address`, `rl78_mode_code_base_reg_class`, `rl78_regno_mode_code_ok_for_base_p`, `rl78_es_addr`, `rl78_es_base`.
- Frontend/target glue: `rl78_register_pragmas`.
- Assembly/output helpers: `rl78_output_symbol_ref`, `rl78_output_labelref`, `rl78_output_aligned_common`.
- Optimization/devirtualization helpers: `rl78_peep_movhi_p`, `rl78_setup_peep_movhi`, `rl78_real_insns_ok`, `rl78_virt_insns_ok`, `rl78_flags_already_set`, `rl78_emit_libcall`.

## Control Flow
- The file itself has no control flow; it is a declaration contract.
- Function families imply the backend's main phases: expanders, address legality, devirtualization support, assembly printing, and section/output handling.

## Dependencies
- Includes `tree.h` for `ERROR_MARK` use in the default parameter of `rl78_as_legitimate_address`.
- Depends on GCC RTL and machine-mode types being visible to includers.
- Closely mirrors implementations in `rl78.cc` and potentially call sites in MD files or other backend code.

## Integration Points
- Shared declaration boundary between the RL78 implementation file, target macros, and machine description generated code.
- The presence of both expander and printing helpers shows this header spans frontend-visible builtins/attributes and low-level assembly emission.

## Risks
- Prototype drift is the main concern, especially for functions with GCC-specific types and C++ default arguments.
- Because many of these functions are target hooks or MD-callable helpers, a signature mismatch can break generated code in ways that are not local to this header.

## Test/Build Signals
- Compile-time type checking is the primary signal.
- Any source or generated MD code including this header will quickly expose missing declarations or signature mismatches.
