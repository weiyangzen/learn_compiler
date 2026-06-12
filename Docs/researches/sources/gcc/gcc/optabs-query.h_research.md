# Research: sources/gcc/gcc/optabs-query.h

## Purpose
Declares inline and external query helpers for optab availability, exposing a compact API for instruction lookup, extraction support, vector/atomic capability checks, and general "can this be implemented?" decisions.

## Important APIs/data structures
- Inline handlers: `convert_optab_p`, `optab_handler`, `convert_optab_handler`, `direct_optab_handler`, `get_vec_cmp_icode`, `get_vec_cmp_eq_icode`, `get_vcond_mask_icode`, `trapv_unoptab_p`, `trapv_binoptab_p`.
- `enum extraction_pattern` and `class extraction_insn`.
- External query API: `get_best_reg_extraction_insn`, `get_best_mem_extraction_insn`, `can_extend_p`, `can_float_p`, `can_fix_p`, `can_vec_perm_const_p`, `supports_vec_gather_load_p`, `supports_vec_scatter_store_p`, `can_open_code_p`, `can_implement_p`, etc.
- Templated typed wrapper around `find_widening_optab_handler_and_mode`.

## Control flow
The inline functions mostly encode optab indexes into a compact `scode` and forward to `raw_optab_handler`, adding assertions about direct vs conversion optabs. The rest of the file provides declarations so middle-end code can ask richer questions without depending on implementation details.

## Dependencies
- `insn-opinit.h` and `target.h`.
- Mode wrappers such as `opt_machine_mode`, `opt_scalar_int_mode`, and vector permutation types.

## Integration points
This header is widely reusable across tree, RTL, and target-independent middle-end code. It defines the common vocabulary for querying direct instruction handlers and higher-level support predicates implemented in `optabs-query.cc`.

## Risks
- Inline encoding logic must stay aligned with the underlying raw optab table layout.
- Because many helpers are heavily used, small API changes can have widespread fallout.

## Test/build signals
Compile-time breakage is the main local signal. Behavioral correctness depends on the implementation file plus target optab table generation, and is exercised indirectly by many codegen tests.
