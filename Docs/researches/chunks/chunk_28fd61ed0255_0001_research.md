# Chunk Research: chunk_28fd61ed0255_0001

Source: `sources/gcc/gcc/varasm.cc`  
Line range: 1-8739

## Scope

This chunk covers nearly all of GCC's `varasm.cc`, the backend layer responsible for assembler output outside normal function instruction emission. It manages sections, static variables, constant pools, aliases, weak symbols, visibility, TLS model defaults, object blocks/section anchors, file-level assembler directives, and the beginning of ELF string/ascii output helpers. The requested range stops in the body prologue of `default_elf_asm_output_ascii`, so that function is only partially visible.

## Main APIs and Responsibilities

- Section creation and lookup: `get_unnamed_section`, `get_noswitch_section`, `get_section`, `get_named_section`, `get_named_text_section`, `default_*_asm_named_section`, `switch_to_section`.
- Function section selection and emission: `default_function_section`, `function_section`, `current_function_section`, `unlikely_text_section`, `switch_to_other_text_partition`, `decide_function_section`, `assemble_start_function`, `assemble_end_function`.
- Variable RTL and emission: `set_user_assembler_name`, `decode_reg_name_and_count`, `make_decl_rtl`, `make_decl_rtl_for_debug`, `align_variable`, `get_variable_section`, `assemble_variable`, `assemble_undefined_decl`.
- Basic assembler output helpers: `assemble_asm`, `assemble_addr_to_section`, constructor/destructor section emitters, `assemble_zeros`, `assemble_align`, `assemble_string`, `assemble_integer`, `assemble_real`.
- Tree constant pool: `constant_pool_htab`, `output_constant_def`, `lookup_constant_def`, `tree_output_constant_def`, plus hashing/comparison via `const_hash_1` and `compare_constant`.
- RTX constant pool: `init_varasm_status`, `force_const_mem`, `get_pool_constant`, `get_pool_constant_mark`, `get_pool_mode`, `constant_pool_empty_p`, `output_shared_constant_pool`.
- Static initializer validation/output: `compute_reloc_for_constant`, `output_addressed_constants`, `initializer_constant_valid_p`, `initializer_constant_valid_for_bitfield_p`, `output_constant`, `output_constructor`.
- Weak, alias, visibility, COMDAT, and TM clone support: `declare_weak`, `merge_weak`, `weak_finish`, `assemble_alias`, `do_assemble_alias`, `do_assemble_symver`, `record_tm_clone_pair`, `finish_tm_clone_pairs`, `default_assemble_visibility`, `maybe_assemble_visibility`, `make_decl_one_only`.
- Default target hooks and binding logic: `init_varasm_once`, `decl_default_tls_model`, `default_section_type_flags`, `categorize_decl_for_section`, `default_elf_select_section`, `default_unique_section`, `default_select_rtx_section`, `default_elf_select_rtx_section`, `default_encode_section_info`, `default_binds_local_p*`, `decl_binds_to_current_def_p`, `decl_replaceable_p`.
- Object blocks and section anchors: `place_block_symbol`, `get_section_anchor`, `output_object_blocks`, `default_use_anchors_for_symbol_p`.
- File-level/default output hooks: `default_file_start`, `file_end_indicate_exec_stack`, `file_end_indicate_split_stack`, `output_file_directive`, `make_debug_expr_from_rtl`, `default_elf_asm_output_limited_string`, and the start of `default_elf_asm_output_ascii`.

## Control Flow

Initialization begins in `init_varasm_once`, which creates global hash tables for named sections, object blocks, and tree constants, creates the shared RTX constant pool, installs standard sections when target macros exist, creates no-switch common/local/TLS common sections, calls `targetm.asm_out.init_sections`, and initializes the pending external set when supported.

Decl RTL creation flows through `make_decl_rtl`. It validates storage class, handles duplicate calls, global register variables, constants already assigned to the tree constant pool, explicit assembler names, section/common interactions, weak/common exclusion, object block symbol creation, `SYMBOL_REF` construction, MEM wrapping, and `targetm.encode_section_info`. Debug-only RTL creation uses `make_decl_rtl_for_debug` with alias-set creation suppressed.

Variable output flows through `assemble_variable`: reject external/global-register/already-written cases, complete layout, mark `TREE_ASM_WRITTEN`, validate size, compute alignment, apply ASAN red-zone alignment, compute section, globalize/visibility-mark public decls, output addressed constants, then either place the symbol in an object block, emit a no-switch common/local definition, or switch to the selected section and emit label plus initializer/zeros. `assemble_variable_contents` performs the label and data emission and pads mergeable sections to entity size.

Function output flows through `decide_function_section`, `assemble_start_function`, and `assemble_end_function`. Section selection considers hot/cold partitioning, startup/exit/cold/hot frequency, target hooks, explicit sections, COMDAT constraints, and text subsection naming. Function start emits deferred constant pools if configured, aligns hot/cold partitions, emits debug hooks, globalization/visibility, preservation marks, patchable entry regions, the function label, and no-split-stack tracking. Function end emits size directives, late constant pools if configured, and hot/cold end labels.

Constant output has two major paths. Tree constants are file-wide: `output_constant_def` inserts or finds a `constant_descriptor_tree`, assigns an internal `LC` label, constructs a synthetic `VAR_DECL`, builds a MEM around a `SYMBOL_REF`, and either defers or emits contents. RTX constants are per-function or shared depending on `targetm.use_blocks_for_constant_p`; `force_const_mem` hashes the RTX, creates a descriptor, assigns offsets/labels, and returns a const MEM. `output_constant_pool` marks referenced pool entries by scanning instructions, recomputes offsets, optionally emits prologue/epilogue, and writes marked constants. `output_shared_constant_pool` may optimize aliases between duplicate/subconstant encodings before emitting.

Static initializer output starts with `output_constant`, which strips safe no-op conversions, dispatches by type code, and emits integer, float, complex, `_BitInt`, array/vector/string, record, union, and constructor data. Aggregate constructors use `output_constructor` and helper routines for array ranges, regular fields, bitfields, flexible array members, raw data constants, reverse storage order, padding, and nested bitfield state.

Alias/weak output is staged. `assemble_external` and `assemble_external_libcall` queue references for late processing, while `process_pending_assemble_externals` emits only used external/libcall symbols. `assemble_alias` validates weakref/alias support, marks cgraph/varpool alias state, and either emits immediately or queues in `alias_pairs`. `do_assemble_alias` emits weakref, `ASM_OUTPUT_DEF`, weak alias, ifunc type, globalization, and visibility directives as supported. `weak_finish` drains pending weak and weakref lists with target-specific weak directives.

Section switching and object block flushing are late-stage operations. `switch_to_section` resolves retain-attribute mismatches, skips redundant switches, dispatches to named/unnamed callbacks, and marks sections declared. `place_block_symbol` computes object offsets, alignment, ASAN red-zone sizes, and alias target offsets inside an `object_block`. `output_object_blocks` sorts blocks deterministically and writes anchors plus object contents in section order.

## State and Data Structures

- Global assembler/section state: `text_section`, `data_section`, `readonly_data_section`, `sdata_section`, `ctors_section`, `dtors_section`, `bss_section`, `sbss_section`, `tls_comm_section`, `comm_section`, `lcomm_section`, `bss_noswitch_section`, `exception_section`, `eh_frame_section`, `in_section`.
- Function partition state: `first_function_block_is_cold`, `in_cold_section_p`, `cold_function_name`, `saw_no_split_stack`, `crtl->subsections.*`.
- Symbol naming and object tracking: `const_labelno`, `anchor_labelno`, `first_global_object_name`, `weak_global_object_name`, `size_directive_output`, `last_assemble_variable_decl`.
- Section/object hash tables: `section_htab`, `object_block_htab`, `unnamed_sections`; hashers compare named sections by name and object blocks by section.
- Constant pools: `const_desc_htab` for tree constants, `shared_constant_pool`, and per-function `crtl->varasm.pool`; RTX descriptors track `mem`, `sym`, `constant`, `offset`, `mode`, `align`, `labelno`, and `mark`.
- Deferred symbol queues: `pending_assemble_externals`, `pending_libcall_symbols`, `pending_assemble_externals_processed`, `pending_assemble_externals_set`, `weak_decls`, `weakref_targets`, `alias_pairs`.
- Transactional memory clone mapping: `tm_clone_hash` mapping original decls to TM clones, drained deterministically by UID.
- Constructor output state: `oc_outer_state` and `oc_local_state` carry byte/bitfield buffering, total bytes emitted, active field/index/value, reverse storage order, and array lower bounds.

## Dependencies

This chunk is tightly coupled to GCC tree, RTL, symtab, cgraph, varpool, target-hook, and diagnostic infrastructure. It includes and relies on headers such as `target.h`, `rtl.h`, `tree.h`, `emit-rtl.h`, `cgraph.h`, `varasm.h`, `output.h`, `langhooks.h`, `asan.h`, `rtl-iter.h`, `file-prefix-map.h`, and `gimple-expr.h`.

Target hooks and macros are central dependencies: `targetm.asm_out.*`, `targetm.section_type_flags`, `targetm.binds_local_p`, `targetm.strip_name_encoding`, `targetm.in_small_data_p`, `targetm.addr_space.*`, `ASM_OUTPUT_*`, `ASM_DECLARE_*`, `GLOBAL_ASM_OP`, `TEXT_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `HAVE_COMDAT_GROUP`, `HAVE_GAS_SHF_MERGE`, `ELF_ASCII_ESCAPES`, and many related feature macros govern emitted assembly and available code paths.

Optimization and language state also influence behavior: `flag_section_anchors`, `flag_merge_constants`, `flag_function_sections`, `flag_data_sections`, `flag_reorder_functions`, `flag_pic`, `flag_shlib`, `flag_tls_default`, `flag_sanitize`, `in_lto_p`, `optimize`, current `cfun/crtl`, cgraph frequencies, DECL attributes (`retain`, `weak`, `weakref`, `no_split_stack`, `ifunc`) and visibility/comdat/common/TLS flags.

## Risks and Edge Cases

- Section flag conflicts are diagnosed in `get_section`, but retained sections with the same name can temporarily reuse/adjust existing section state in `switch_to_section`; incorrect flag merging would produce invalid assembler section declarations.
- Object block placement depends on constant known sizes, alignment, ASAN red-zone sizing, merge-section exclusion, and alias target offsets. A missed size/alignment adjustment can corrupt section-anchor addressing.
- `TREE_ASM_WRITTEN` is used both for actual decls and constant expressions; incorrect early marking can suppress needed output or duplicate constants.
- Tree constant hashing/equality intentionally compares emitted bit patterns, not just semantic equality. Type mode/precision, reverse storage order, constructor indexes, and label/symbol offsets are all relevant and easy to mishandle.
- `output_addressed_constants` must run before decoding address constants; otherwise `decode_addr_const` asserts when it sees an addressed constant that has no label.
- Deferred constants rely on `n_deferred_constants` and instruction scanning in `mark_constant_pool`; stale counts or missed patterns can leave referenced constants un-emitted.
- Static constructor output handles bitfields byte-by-byte and storage order explicitly. Nested constructors, flexible array members, `RAW_DATA_CST`, `_BitInt`, and reverse storage order are high-risk paths.
- Global register variables mutate decl state on invalid declarations, including clearing assembler names, resetting hard-register state, and marking external to avoid downstream SSA/RTL issues.
- Weak/alias support varies by target macros. Several branches warn or error only under certain combinations, and delayed queues must be pruned to avoid duplicate weak directives.
- Binding-local decisions depend on LTO plugin resolutions, visibility, weak/common/comdat state, PIC/shared-library mode, protected data behavior, and ifunc/weakref exceptions.
- ASAN-protected globals and strings alter alignment and add red zones in both ordinary emission and object block emission; categorization avoids mergeable sections for protected strings in certain anchor configurations.
- The chunk stops inside `default_elf_asm_output_ascii`; its full escaping/base64/null-splitting behavior and closing `#endif` are not visible here.

## Unresolved Cross-Chunk References

- `default_elf_asm_output_ascii` begins at lines 8734-8739 but its loop body and completion are outside this chunk.
- Post-8739 helpers likely include the rest of ELF ASCII/base64 emission, init/fini array sections, ident output, COMDAT section switching, VTV COMDAT handling, and final external output conditionals, which are referenced by prototypes or earlier calls in this chunk.
- `handle_vtv_comdat_section` is declared and called in this chunk but its definition is beyond the requested line range.
- `elf_init_array_section`, `elf_fini_array_section`, and related constructor/destructor array helpers are referenced in the file outline after this range but not visible in the requested chunk.
- Many behaviors are target-defined through hooks/macros rather than implemented here; exact assembler syntax and section capabilities require the relevant target backend definitions.
