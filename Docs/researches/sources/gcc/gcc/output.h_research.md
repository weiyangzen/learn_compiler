# Research: sources/gcc/gcc/output.h

## Purpose
`output.h` is GCC's central backend declaration header for assembly emission. It exposes interfaces used during final RTL emission (`final.cc`) and variable/section/constant emission (`varasm.cc`), plus the shared section model and global emission state needed across the backend.

## Important APIs/data structures
- Final-pass / instruction emission APIs:
  - `init_final`, `app_enable`, `app_disable`
  - `dbr_sequence_length`, `init_insn_lengths`, `get_attr_length`, `get_attr_min_length`, `shorten_branches`
  - `final_start_function`, `final_end_function`, `final`, `final_scan_insn`
  - `alter_subreg`, `output_operand`, `output_operand_lossage`, `output_asm_insn`
  - `insn_current_reference_address`, `label_to_alignment`, `output_asm_label`, `output_address`, `output_addr_const`
  - `leaf_function_p`, `final_forward_branch_p`, `only_leaf_regs_used`, `leaf_renumber_regs_insn`, `get_insn_template`
- Varasm / declaration emission APIs:
  - `weak_finish`, `decode_reg_name`, `decode_reg_name_and_count`
  - `do_assemble_alias`, `do_assemble_symver`, `default_assemble_visibility`, `assemble_asm`
  - `assemble_function_label_raw`, `assemble_function_label_final`, `assemble_start_function`, `assemble_end_function`
  - `assemble_variable`, `assemble_undefined_decl`, `align_variable`, `assemble_external`
  - `assemble_zeros`, `assemble_align`, `assemble_string`, `assemble_external_libcall`
  - `assemble_label`, `assemble_name_raw`, `assemble_name_resolve`, `assemble_name`
  - `integer_asm_op`, `assemble_integer_with_op`, `default_assemble_integer`, `assemble_integer`
  - `assemble_real`, `assemble_addr_to_section`, `output_shared_constant_pool`, `output_object_blocks`, `output_quoted_string`
- Section model:
  - `enum section_flag`
  - `enum section_category`
  - `section_common`, `named_section`, `unnamed_section`, `noswitch_section`, and tagged union `section`
  - `SECTION_STYLE(SECT)` helper macro
- Section/query/manipulation APIs:
  - `get_unnamed_section`, `get_section`, `get_named_section`, `get_variable_section`
  - `mergeable_constant_section` overloads, `function_section`, `unlikely_text_section`, `current_function_section`, `switch_to_other_text_partition`
  - `get_cdtor_priority_section`, `unlikely_text_section_p`, `switch_to_section`, `output_section_asm_op`
  - Default section-selection and naming hooks such as `default_select_section`, `default_elf_select_section`, `default_unique_section`, `categorize_decl_for_section`, `default_*_asm_named_section`
- Exported globals:
  - `final_sequence`, `asm_out_file`, `current_output_insn`, `this_is_asm_operands`, `insn_noperands`
  - section singletons such as `text_section`, `data_section`, `readonly_data_section`, `bss_section`, `eh_frame_section`, etc.
  - `in_section`, `in_cold_section_p`, `first_global_object_name`, `weak_global_object_name`, `user_label_prefix`, and object-declaration bookkeeping globals.

## Control flow
- Function code emission is staged:
  - `assemble_start_function` emits function-level metadata and pool setup.
  - `final_start_function` initializes final-pass state for the RTL body.
  - `final` and `final_scan_insn` walk and emit instructions, using helpers for template lookup, operand formatting, branch lengths, and delayed-branch state.
  - `final_end_function` and `assemble_end_function` close out function emission.
- Data/constant emission flows through the `assemble_*` family, with section selection handled by `get_*section`, `switch_to_section`, and default target hooks.
- Section management is abstracted through the `section` union:
  - named sections carry a section name and optional decl association,
  - unnamed sections switch via callback/data pairs,
  - noswitch sections emit declarations via callbacks instead of explicit section switching.
- Default target hooks provide fallback implementations for section naming, external emission, labels, unwind labels, constructor/destructor sections, address cost, and file prologue/epilogue output.

## Dependencies
- The header depends on core GCC IR and backend types that are declared elsewhere: `rtx`, `rtx_insn`, `rtx_sequence`, `tree`, `section`, `REAL_VALUE_TYPE`, `machine_mode`, `scalar_float_mode`, `addr_space_t`, `align_flags`, and `object_block`.
- It references implementations in `final.cc` and `varasm.cc` directly in comments.
- Uses GCC garbage-collection annotations (`GTY`) on section structures and globals.
- Formatting helpers depend on `FILE *`, GCC version gating, and the custom `__asm_fprintf__` format attribute.

## Integration points
- `final.cc` provides most instruction-emission and final-pass implementations referenced here.
- `varasm.cc` provides most declaration/data/section emission implementations.
- Target backends integrate through the numerous `default_*` functions, section hooks, visibility hooks, and prologue/epilogue helpers.
- The rest of the backend uses this header as the shared contract for emitting RTL, constants, labels, aliases, sections, and object layout metadata.
- Section-category and section-flag types provide a common language between generic backend code and target-specific section-selection policies.

## Risks
- This header is a dense, high-fanout backend API surface; signature changes can impact instruction emission, varasm, section management, and multiple target hooks at once.
- The exported global state (`asm_out_file`, `current_output_insn`, `in_section`, etc.) implies strong sequencing assumptions and makes reentrancy or parallel emission difficult.
- Section handling is polymorphic through flags, callbacks, and a tagged union; misuse of `SECTION_STYLE` or incorrect callback/data pairing could corrupt output selection.
- Several declarations are only contracts with comments for semantics; correctness depends on consumers following staging rules such as start/final/end function ordering and proper section switching.
- GCC-version-dependent formatting attributes and `GTY`-annotated section structures mean portability and GC safety are both configuration-sensitive.

## Test/build signals
- There are no local selftests in this header, but it carries clear build/configuration signals:
  - `#ifdef BUFSIZ` gates `asm_out_file`.
  - `GCC_VERSION >= 3004` controls `ATTRIBUTE_ASM_FPRINTF`.
  - `GTY` annotations indicate participation in GCC's garbage-collection build machinery.
- The comments document the intended ownership split between `final.cc` and `varasm.cc`, which is a useful structural signal when tracing backend build failures or missing definitions.
