# Research: sources/gcc/gcc/varasm.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_28fd61ed0255_0001: lines 1-8739
- chunk_75edf17a5d19_0002: lines 8740-9125

## Synthesized Findings

### chunk_28fd61ed0255_0001 lines 1-8739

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


### chunk_75edf17a5d19_0002 lines 8740-9125

# Chunk Research: chunk_75edf17a5d19_0002

Source path: `sources/gcc/gcc/varasm.cc`
Line range: 8740-9125

## Scope and Role

This chunk covers the end of GCC varasm's ELF ASCII/string emission helper, the ELF `.init_array`/`.fini_array` constructor and destructor section helpers, the default `.ident` output hook, COMDAT section switching for ELF and PE/COFF-like targets, VTV-specific COMDAT naming, and `varasm_cc_finalize` reset logic.

The range begins inside `default_elf_asm_output_ascii`; its signature and initial locals are just before the chunk. The range ends at the generated GTY include for this source file.

## Visible APIs and Entry Points

- `default_elf_asm_output_ascii(FILE *f, const char *s, unsigned int len)` is partially visible from line 8740 onward. It outputs arbitrary byte sequences for ELF targets using `.ascii`, `.string`, `.skip`, and optionally `.base64`.
- `get_elf_initfini_array_priority_section(int priority, bool constructor_p)` is a private helper that chooses or creates `.init_array`, `.fini_array`, or priority-suffixed variants.
- `default_elf_init_array_asm_out_constructor(rtx symbol, int priority)` emits a constructor address into the selected `.init_array` section.
- `default_elf_fini_array_asm_out_destructor(rtx symbol, int priority)` emits a destructor address into the selected `.fini_array` section.
- `default_asm_output_ident_directive(const char *ident_str)` is the default target hook implementation for targets with an assembler `.ident` directive.
- `switch_to_comdat_section(section *sect, tree decl)` switches to a COMDAT-capable section, using target named-section hooks directly when required.
- `handle_vtv_comdat_section(section *sect, const_tree decl)` is a local helper for VTV map variables that need unique COMDAT names.
- `varasm_cc_finalize()` resets file-scope varasm state for teardown or reuse.

## Control Flow

- The visible body of `default_elf_asm_output_ascii` iterates byte-by-byte until `s == limit`. It closes the current `.ascii` quote whenever the current textual chunk reaches 60 emitted characters.
- It maintains `last_null` as a cache of the next NUL byte. If the current range through the next NUL is short enough for `ELF_STRING_LIMIT`, the code prefers string-oriented output.
- When `BASE64_ASM_OP` is available and compile-time assumptions hold for 8-bit bytes and ASCII-compatible character codes, the function estimates whether base64 is shorter than escaped textual output. If base64 wins for at least three input bytes, it closes any active `.ascii` chunk, emits `BASE64_ASM_OP`, encodes bytes in groups of three, adds `=` padding for the final partial group, marks `prev_base64`, and resumes the outer loop after the encoded span.
- If base64 is unavailable or not profitable, the function either emits a limited NUL-terminated string via `default_elf_asm_output_limited_string`, emits repeated NUL bytes with `ASM_OUTPUT_SKIP`, or appends one escaped byte to the current `.ascii` directive.
- `get_elf_initfini_array_priority_section` formats priority-specific names as `.init_array.NNNNN` or `.fini_array.NNNNN` when priority differs from `DEFAULT_INIT_PRIORITY`. For the default priority, it lazily initializes and reuses cached section pointers.
- The constructor and destructor hooks are thin wrappers: choose the section, then call `assemble_addr_to_section(symbol, sec)`.
- `default_asm_output_ident_directive` branches on `symtab->state`. During parsing it creates a synthetic top-level asm string via `symtab->finalize_toplevel_asm`; after parsing it writes directly to `asm_out_file`.
- `switch_to_comdat_section` has preprocessor-selected behavior. On ELF it calls `targetm.asm_out.named_section` with `SECTION_LINKONCE` and then updates `in_section`. On non-ELF PE/COFF-style targets it synthesizes a section name using `$` plus either an identifier node or `DECL_COMDAT_GROUP`, calls the same target hook, and updates `in_section`. Other targets fall back to `switch_to_section`.
- `handle_vtv_comdat_section` passes the declaration name to `switch_to_comdat_section`, so VTV variables in `.vtable_map_vars` get separate COMDAT names.
- `varasm_cc_finalize` clears cached section pointers, labels, pending external/libcall state, weak/alias state, trampoline and constant-pool state, VTV-related init/fini array caches, and optional `ASM_OUTPUT_EXTERNAL` tracking state.

## State and Data

- `default_elf_asm_output_ascii` uses local state `bytes_in_chunk`, `last_null`, `last_base64`, and `prev_base64` to avoid rescanning, keep assembler directives within practical line lengths, and prevent unprofitable alternation around base64 spans.
- Escaping is driven by `ELF_ASCII_ESCAPES`: value `0` means emit the byte directly, value `1` means emit octal `\ooo`, and any other value is emitted after a backslash as a named escape.
- The base64 path uses a stack buffer sized from `ELF_STRING_LIMIT`, a fixed `base64_enc` alphabet, and emits a complete quoted assembler operand ending in newline.
- `elf_init_array_section` and `elf_fini_array_section` are `static GTY(()) section *` caches for default-priority constructor and destructor sections. `varasm_cc_finalize` explicitly nulls both.
- `switch_to_comdat_section` mutates global `in_section` after direct named-section emission. This mirrors a section switch without calling the generic `switch_to_section` path.
- `varasm_cc_finalize` resets many globals defined earlier in the file, including section caches (`text_section`, `data_section`, `readonly_data_section`, BSS/TLS/common sections, exception/EH sections), object block tables, constant pool state, weak declarations, alias pairs, transactional-memory clone state, and trampoline counters.

## Dependencies

- This chunk is compiled under `#ifdef ELF_ASCII_ESCAPES`; the visible string/ASCII routines depend on target definitions such as `ELF_ASCII_ESCAPES`, `ELF_STRING_LIMIT`, `STRING_ASM_OP`, `ASCII_DATA_ASM_OP`, `ASM_OUTPUT_SKIP`, and optionally `BASE64_ASM_OP`.
- The base64 path also depends on `BITS_PER_UNIT`, `CHAR_BIT`, and compile-time checks that the host character constants match the expected ASCII byte values.
- Section helpers depend on GCC varasm section APIs and flags: `get_section`, `SECTION_WRITE`, `SECTION_NOTYPE`, `SECTION_LINKONCE`, `SECTION_STYLE`, `SECTION_NAMED`, `switch_to_section`, and `targetm.asm_out.named_section`.
- Constructor/destructor emission depends on RTL `rtx` symbols and `assemble_addr_to_section`.
- The ident hook depends on `symtab`, `PARSING`, `ACONCAT`, `build_string`, `finalize_toplevel_asm`, and the global `asm_out_file`.
- COMDAT naming depends on GCC tree accessors and predicates such as `TREE_CODE`, `IDENTIFIER_NODE`, `IDENTIFIER_POINTER`, `DECL_COMDAT_GROUP`, and `DECL_NAME`, plus target macro `TARGET_PECOFF`.
- `varasm_cc_finalize` depends on numerous file-scope globals declared in earlier chunks, including optional `pending_assemble_externals_set` guarded by `ASM_OUTPUT_EXTERNAL`.

## Risks and Invariants

- The visible range begins after initialization of `limit`, `last_null`, and `last_base64`; understanding pointer invariants requires the preceding lines. In particular, `last_null` starts as `NULL`, and the code compares pointers via `uintptr_t` before it has found the first NUL.
- The base64 profitability estimate must stay synchronized with actual escaping rules and assembler syntax lengths. If `STRING_ASM_OP`, `ELF_ASCII_ESCAPES`, or base64 assembler behavior changes, the estimate could choose larger or invalid output.
- The base64 encoder mutates the loop variable `s` inside the inner encoding loop and then sets `s = t - 1` before continuing the outer loop. Off-by-one changes here would skip or duplicate bytes.
- `default_elf_asm_output_ascii` uses `default_elf_asm_output_limited_string(f, s)` when `p` is the next NUL and then sets `s = p`; this relies on the outer `for` increment to advance past the NUL already emitted by `.string`.
- Runs of two or more NUL bytes are emitted with `ASM_OUTPUT_SKIP`; targets must interpret that as zero-filled output in the current section for this optimization to be correct.
- `get_elf_initfini_array_priority_section` uses `char buf[18]` and `%s.%.5u`. The intended priority width is five digits; unexpected priority ranges or signed negative values would stress this fixed buffer assumption.
- `default_asm_output_ident_directive` quotes `ident_str` directly. Correctness depends on callers providing text that is safe for assembler string syntax or on prior escaping elsewhere.
- `switch_to_comdat_section` directly sets `in_section = sect` after emitting a named section. Any future generic side effects added to `switch_to_section` would not automatically occur on these direct paths.
- The PE/COFF fallback comment says neither `OBJECT_FORMAT_PE` nor `OBJECT_FORMAT_COFF` is set here, so it relies on `TARGET_PECOFF`; this is target-configuration-sensitive.
- `handle_vtv_comdat_section` assumes `decl` has a usable `DECL_NAME`. One visible caller passes `block->sect->named.decl`, so null or unexpected declarations would break unique VTV COMDAT naming.
- `varasm_cc_finalize` deletes `pending_assemble_externals_set` only when `ASM_OUTPUT_EXTERNAL` is defined. Callers must not retain pointers into any reset state after finalization.

## Unresolved Cross-Chunk References

- The signature, opening locals, and `#ifdef ELF_ASCII_ESCAPES` start for `default_elf_asm_output_ascii` are before line 8740. The earlier part also documents the default ELF limited string helper used in this chunk.
- Macro definitions for `ELF_ASCII_ESCAPES`, `ELF_STRING_LIMIT`, `STRING_ASM_OP`, and `BASE64_ASM_OP` are in target headers such as `gcc/config/elfos.h`, not in this chunk.
- The callers of `default_elf_asm_output_ascii` are usually target macros such as `ASM_OUTPUT_ASCII`; the macro binding is outside this source range.
- `handle_vtv_comdat_section` is called earlier from variable emission and object-block output when the section name is `.vtable_map_vars`. Those callers are outside this chunk and determine what declarations reach the helper.
- The definitions and lifecycle of most globals reset by `varasm_cc_finalize` are in earlier chunks of `varasm.cc`; this chunk shows the reset list but not the allocation and normal use sites.
- The generated include `gt-varasm.h` is not visible here. It likely contains garbage-collection metadata for `GTY` state such as the init/fini section caches.

