# Research: sources/gcc/gcc/except.cc

## Purpose
`except.cc` is GCC's RTL-side exception handling implementation. It takes the EH region tree created earlier in the pipeline, assigns runtime-facing filter/action data, builds landing pads, annotates throwing instruction ranges, expands EH-related builtins, and emits the language-specific data area (LSDA) or SjLj metadata that the unwinder consumes.

## Important APIs/data structures
- Global state:
  - `call_site_base` tracks numbering of call-site records across hot/cold sections.
  - `type_to_runtime_map` memoizes the mapping from frontend types to runtime type objects.
  - `sjlj_fc_type_node` and the cached `sjlj_fc_*_ofs` fields describe the synthetic `SjLj_Function_Context` layout used by setjmp/longjmp unwinding.
- `call_site_record_d` stores one call-site table entry: `landing_pad` plus action index.
- `action_record` represents one LSDA action record as `(filter, next)` with deduplicated offsets in a hash table.
- EH tree construction and lookup:
  - `init_eh`, `init_eh_for_function`
  - `gen_eh_region_*`, `gen_eh_region_catch`, `gen_eh_landing_pad`
  - `get_eh_region_from_number*`, `get_eh_landing_pad_from_number*`, `get_eh_region_from_lp_number*`
- Filter/type encoding:
  - `add_type_for_runtime`, `lookup_type_for_runtime`
  - `assign_filter_values`
  - `collect_one_action_chain`, `add_action_record`, `add_call_site`
- Landing-pad and pass entry points:
  - `finish_eh_generation`
  - `make_pass_set_nothrow_function_flags`
  - `make_pass_convert_to_eh_region_ranges`
- Builtin expanders:
  - `expand_builtin_eh_pointer`, `expand_builtin_eh_filter`, `expand_builtin_eh_copy_values`
  - `expand_builtin_unwind_init`, `expand_builtin_eh_return_data_regno`
  - `expand_builtin_extract_return_addr`, `expand_builtin_frob_return_addr`
  - `expand_builtin_eh_return`, `expand_eh_return`, `expand_builtin_extend_pointer`
- Emission and diagnostics:
  - `output_function_exception_table`
  - `dump_eh_tree`, `debug_eh_tree`, `verify_eh_tree`

## Control flow
- Initialization:
  - `init_eh` exits early if `flag_exceptions` is off, otherwise allocates the type map and, for `UI_SJLJ`, builds a tree type that mirrors `unwind-sjlj.c`'s runtime context.
  - `init_eh_for_function` allocates `cfun->eh` and seeds region/landing-pad vectors with a null slot at index 0.
- Region construction:
  - `gen_eh_region` links a new node into the current function's EH tree and records it in `region_array`.
  - Specialized helpers populate catches, allowed type lists, and landing pads while also registering runtime types.
- Filter/action lowering:
  - `assign_filter_values` walks `region_array`, fills `ttype_data`, and assigns integer filters to catches and exception specifications.
  - `collect_one_action_chain` recursively encodes nested EH semantics into action chains, with sentinel values for cleanup-only, no-action, and must-not-throw paths.
- Landing-pad generation:
  - `finish_eh_generation` dispatches to `sjlj_build_landing_pads` or `dw2_build_landing_pads`, then redirects EH CFG edges from post-landing-pad blocks to real runtime entry blocks.
  - The DWARF2 path emits target-specific receiver code and materializes `exc_ptr_reg` / `filter_reg`.
  - The SjLj path assigns compact dispatch indices, marks throwing instructions with call-site updates, builds entry/exit registration calls, and creates a dispatch block.
- RTL annotation and cleanup:
  - `make_reg_eh_region_note*`, `get_eh_region_and_lp_from_rtx`, `can_throw_internal`, `can_throw_external`, `insn_nothrow_p`, and `can_nonlocal_goto` interpret or propagate `REG_EH_REGION` notes.
  - `set_nothrow_function_flags` scans RTL and marks functions or caller edges `nothrow` when safe.
- Late EH table preparation:
  - `convert_to_eh_region_ranges` converts per-insn region notes into non-overlapping `NOTE_INSN_EH_REGION_BEG/END` ranges and builds call-site vectors section-by-section.
  - `output_function_exception_table` emits the final LSDA in the exception section, including call-site tables, action records, type tables, and exception-specification data.

## Dependencies
- Included headers show this file sits at the intersection of RTL (`rtl.h`, `emit-rtl.h`, `cfgrtl.h`), trees (`tree.h`, `builtins.h`, `tree-pass.h`), EH interfaces (`except.h`), low-level expansion helpers (`explow.h`, `expr.h`, `calls.h`, `stmt.h`), DWARF output (`dwarf2asm.h`, `dwarf2.h`), CFG/loop manipulation (`cfghooks.h`, `cfgloop.h`), and target hooks (`target.h`, `common/common-target.h`, `langhooks.h`).
- The code depends heavily on target hooks:
  - unwind style via `targetm_common.except_unwind_info`
  - personality/type formatting via `targetm.asm_out.*`
  - landing-pad receivers and EH return registers via `targetm.*`
- It also depends on `cfun`/`crtl` state being prepared by earlier tree EH lowering and RTL expansion passes.

## Integration points
- Upstream:
  - Consumes EH tree shape and throw-statement mappings established before RTL, as described in the file header comments.
  - Uses region numbers referenced by EH builtins lowered elsewhere.
- Downstream:
  - Produces landing pads and EH notes consumed by later RTL passes and final assembly emission.
  - Emits LSDA/personality metadata consumed by the runtime unwinder.
  - Updates call graph throwability through `set_nothrow_function_flags`.
- Cross-file:
  - Uses `plus_constant`, `copy_addr_to_reg`, `force_reg`, and address conversion helpers from `explow.cc`.
  - Publishes the public API declared in `except.h`.

## Risks
- The file encodes many sentinel integer conventions (`-3`, `-2`, `-1`, `0`) for action/call-site states. Misinterpreting one path would silently corrupt LSDA semantics.
- The SjLj context layout must exactly match runtime expectations; offset miscalculation would break registration, dispatch, or restore logic.
- Hot/cold partition handling is delicate. `convert_to_eh_region_ranges` and `maybe_add_nop_after_section_switch` are compensating for section-local numbering and the special meaning of landing-pad offset 0.
- EH correctness depends on target hook contracts. Missing or inconsistent receiver, return-register, or section-format hooks can lead to invalid unwinding.
- Several invariants are enforced only with `gcc_assert`, so failures are caught in checking builds rather than recovered from.

## Test/build signals
- Strong internal consistency checks:
  - `gcc_assert` guards region duplication assumptions, builtin region lookups, call-site/dispatch accounting, and verifier expectations.
  - `verify_eh_tree` exists specifically to check EH data structure invariants.
- Diagnostic and debug hooks:
  - `dump_eh_tree` / `debug_eh_tree` expose the nested EH tree and landing-pad assignments.
  - `compute_stack_clash_protection_loop_data` is not here, but this file similarly emits readable dump output in `set_nothrow_function_flags`.
- Build/pipeline signals:
  - Two explicit RTL passes are registered: `nothrow` and `eh_ranges`.
  - LSDA emission paths branch on `UI_SJLJ`, `UI_NONE`, assembler LEB128 support, ARM EABI unwinder mode, and hot/cold splitting, so target-specific build coverage matters.
