# Research: sources/gcc/gcc/config/i386/i386-protos.h

## Purpose
This header is the broad prototype catalog for the x86 backend. It gathers declarations for option handling, RTL expansion, ABI hooks, TLS lowering, PE/SEH support, scheduling hooks, pass factories, address decomposition, and assorted target helpers spread across many i386 source files.

## Important APIs/data structures
- Option and target-attribute entry points:
  `ix86_handle_option`, `ix86_valid_target_attribute_tree`, `ix86_reset_previous_fndecl`.
- Prologue/epilogue and ABI hooks:
  `ix86_expand_prologue`, `ix86_expand_epilogue`, `ix86_expand_split_stack_prologue`, `ix86_call_abi_override`, `ix86_function_arg_regno_p`, `ix86_reg_parm_stack_space`.
- Large RTL expansion surface:
  helpers for moves, arithmetic, comparisons, vector init/extract/permute, stringops, atomic loops, shifts, FP builtins, branch formation, and call expansion.
- PE/Windows integration:
  declarations for symbol handling, section emission, SEH unwinding hooks, and mangling helpers.
- Scheduling/performance hooks:
  `ix86_issue_rate`, `ix86_adjust_cost`, fusion and dispatch helpers, atom reorder hooks, and `ix86_core2i7_init_hooks`.
- Data structures:
  `struct ix86_address` for decomposed memory references and `struct ix86_first_cycle_multipass_data_` for scheduling state.
- Target pass factories:
  `make_pass_insert_vzeroupper`, `make_pass_stv`, `make_pass_insert_endbr_and_patchable_area`, `make_pass_remove_partial_avx_dependency`, `make_pass_x86_cse`, `make_pass_apx_nf_convert`, and `make_pass_align_tight_loops`.
- Misc global exports:
  `internal_label_prefix`, `internal_label_prefix_len`, `ix86_schedule`, `ix86_has_no_direct_extern_access`, and segment address-space constants `ADDR_SPACE_SEG_FS` / `ADDR_SPACE_SEG_GS`.

## Control flow
- The header itself is declarative, but it organizes backend control flow by making cross-file entry points visible.
- GCC's generic middle end, the pass manager, and target-specific source files all include this header to reach the proper x86 hooks for code generation and target behavior.
- Preprocessor guards such as `#ifdef RTX_CODE`, `#ifdef TREE_CODE`, and `#ifdef HAVE_ATTR_cpu` partition declarations by the compilation context that needs them.

## Dependencies
- Depends on many GCC internal types being available beforehand: `rtx`, `rtx_insn`, `machine_mode`, `tree`, `basic_block`, `edge`, `sbitmap`, `poly_int64`, `enum rtx_code`, `function_class`, and more.
- Couples together declarations from multiple implementation files including `i386.cc`, `i386-common.cc`, `i386-expand.cc`, `i386-c.cc`, `winnt.cc`, `winnt-cxx.cc`, and pass implementation units.
- Uses enums defined in other x86 headers such as `calling_abi` and `ix86_fpcmp_strategy`.

## Integration points
- This is effectively the shared ABI for the x86 backend's internal modules.
- `i386-options.cc` relies on it for `ix86_handle_option` and for pass factory declarations referenced by `i386-passes.def`.
- Windows-target support, TLS codegen, vector lowering, register allocation hooks, and scheduling hooks all meet through this header.
- Frontend- or middle-end-owned code can call x86-specific helpers without knowing which implementation file owns them.

## Risks
- Because it aggregates prototypes from many compilation units, stale declarations are a real maintenance risk.
- Conditional declarations under `RTX_CODE` and `TREE_CODE` can hide signature mismatches until a specific translation unit is compiled with a different macro environment.
- The breadth of this file encourages tight coupling across x86 backend subsystems; changing one helper signature can fan out widely.

## Test/build signals
- The strongest signal is successful compilation of all x86 backend translation units; prototype mismatches usually fail quickly.
- Pass registration, scheduling, SEH/PE targets, TLS lowering, and RTL expansion tests all indirectly validate subsets of this header.
- The presence of structured data like `ix86_address` and pass-factory declarations means build failures are likely if related implementation files are renamed or retyped without updating this header.
