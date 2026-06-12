# Research: sources/gcc/gcc/config/mmix/mmix-protos.h

## Purpose
This header is the exported function contract for the MMIX backend implementation in `mmix.cc`. It declares initialization hooks, frame/ABI helpers, asm output routines, compare-selection helpers, prologue/epilogue expansion routines, and exception/debug/alignment utilities that the rest of GCC uses to interact with the MMIX port.

## Important APIs/data structures
- Initialization and ABI/frame helpers:
  - `mmix_init_expanders`
  - `mmix_eh_return_data_regno`
  - `mmix_initial_elimination_offset`
  - `mmix_function_arg_regno_p`
  - `mmix_dynamic_chain_address`
  - `mmix_return_addr_rtx`
  - `mmix_eh_return_stackadj_rtx`
  - `mmix_eh_return_handler_rtx`
  - `mmix_setup_frame_addresses`
- Assembler output helpers:
  - `mmix_text_section_asm_op`, `mmix_data_section_asm_op`
  - `mmix_output_quoted_string`, `mmix_asm_output_ascii`
  - label/definition routines such as `mmix_asm_output_label`, `mmix_asm_output_internal_label`, `mmix_asm_weaken_label`, `mmix_asm_output_labelref`, `mmix_asm_output_def`
  - register stack and layout emitters such as `mmix_asm_output_reg_push`, `mmix_asm_output_reg_pop`, `mmix_asm_output_skip`, `mmix_asm_output_align`
  - common/local/pool/address-vector emitters
- Data/immediate and register helpers:
  - `mmix_intval`
  - `mmix_shiftable_wyde_value`
  - `mmix_output_register_setting`
  - `mmix_opposite_regno`
  - `mmix_local_regno`
  - `mmix_debugger_regno`
  - `mmix_constant_address_p`
  - `mmix_get_hard_reg_initial_val`
- Function/codegen helpers:
  - `mmix_function_profiler`
  - `mmix_use_simple_return`
  - `mmix_make_decl_one_only`
  - `mmix_data_alignment`
  - `mmix_local_alignment`
  - `mmix_secondary_reload_class`
  - `mmix_expand_prologue`
  - `mmix_expand_epilogue`
  - `mmix_asm_preferred_eh_data_format`
- Compare logic under `#ifdef RTX_CODE`:
  - `mmix_select_cc_mode`
  - `mmix_canonicalize_comparison`
  - `mmix_gen_compare_reg`

## Control flow
This file is declarative; it exposes backend entry points rather than implementing them. The implied control flow is:
1. GCC invokes initialization and target hooks declared here during target setup and code generation.
2. The MMIX backend implementation uses these entry points to answer ABI/frame questions, choose register classes, emit assembly, and expand prologue/epilogue code.
3. Compare-related hooks use MMIX-specific condition modes, likely including those declared in `mmix-modes.def`.

## Dependencies
- Depends on GCC core types such as `FILE`, `tree`, `rtx`, `const_rtx`, `machine_mode`, `enum reg_class`, and `enum rtx_code`.
- Explicitly tied to `mmix.cc`, which is named in the header comment as the implementation unit.
- `#ifdef RTX_CODE` avoids exposing `enum rtx_code`-using declarations unless the includer has that type available.

## Integration points
- Primary interface boundary between generic GCC infrastructure and the MMIX backend implementation.
- Closely integrated with MMIX condition-mode selection, frame setup, assembly emission, EH formatting, and reload handling.
- The assembler output helpers indicate direct use by target macros and output routines elsewhere in the MMIX port.

## Risks
- Prototype drift between this header and `mmix.cc` would break compilation immediately.
- Several interfaces are low-level and ABI-sensitive, especially frame offsets, EH register selection, and register-stack emission helpers.
- The `RTX_CODE` guard must remain consistent with inclusion contexts or declarations will become unavailable or ill-formed.

## Test/build signals
- Backend compilation of MMIX sources is the immediate signal that prototypes remain aligned.
- Functional coverage should include prologue/epilogue generation, compare lowering, asm output formatting, EH paths, and debugger register mapping.
- Because the header is pure declarations, most failures surface either as compile-time mismatches or as backend behavioral regressions in MMIX-target tests.
