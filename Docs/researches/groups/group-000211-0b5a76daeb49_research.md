## `sources/binutils-gdb/gas/listing.h`
- Purpose: public interface for GAS listing support: source/macro-expanded listings, symbol listings, page formatting, and diagnostic annotations into listings.
- Important symbols/config: bitmask flags such as `LISTING_LISTING`, `LISTING_SYMBOLS`, `LISTING_MACEXP`, `LISTING_GINSN_SCFI`; `LISTING_DEFAULT` enables source, HLL, and symbols by default. `LISTING_SKIP_COND()` gates whether skipped conditional blocks appear.
- API surface: lifecycle/formatting hooks like `listing_newline`, `listing_file`, `listing_source_file`, `listing_source_line`, `listing_error`, `listing_warning`, `listing_print`, page/title sizing calls, and `listing_override_tail`.
- Dependencies/integration: consumed by parser and diagnostics code (`read.c`, `messages.c`) so listings stay aligned with current source line and warnings/errors.
- Build/config behavior: `NO_LISTING` compiles the feature away via macros mapping functions to no-ops or `s_ignore`, so callers can remain unconditional.
- Risks/study notes: behavior depends on global `listing` state and shared globals like `listing_tail` and `listing_lhs_width*`; flag interactions matter, especially `LISTING_MACEXP` for macro-expanded line emission.

## `sources/binutils-gdb/gas/literal.c`
- Purpose: target-optional literal pool manager for GAS, enabled only under `NEED_LITERAL_POOL`.
- Core function: `add_to_literal_pool(symbolS *sym, valueT addend, segT sec, int size)` deduplicates existing pool entries by scanning fixes in the target section’s fragment chain, otherwise appends zeroed storage plus a relocation fixup.
- Important logic: saves/restores `now_seg`/`now_subseg`, emits data in subsection 0 with `frag_more`, chooses relocation type by `size` (`BFD_RELOC_32` or `BFD_RELOC_64`), and updates `segment_info_type::literal_pool_size`.
- Dependencies: `as.h`, `subsegs.h`, fragment/fixup machinery (`frag_more`, `fix_new`, `seg_info`, `subseg_set`), BFD relocation enums.
- Integration role: backend support code can use this to centralize literal constants/pointers in section-local pools without duplicating relocation entries.
- Risks/study notes: hard-aborts on unsupported sizes; assumes one entry size per section/subsegment and that all calls use the same subsegment, both called out in comments as fragile assumptions.

## `sources/binutils-gdb/gas/macro.c`
- Purpose: full macro system for GAS, covering definition, storage, argument parsing, expansion, repeat-like forms (`IRP`/`IRPC`), and cleanup.
- Important state: global `macro_hash`, `macro_defined`, per-process `macro_number`; macros are stored as `macro_entry` plus linked `formal_entry` lists and a per-macro formal hash.
- Definition path: `macro_init`, `define_macro`, `do_formals`, `buffer_and_nest`. `buffer_and_nest` is central: it captures nested bodies until `ENDM`/`ENDR`, tracks source mapping via synthetic `.linefile`, and updates listings for `LISTING_MACEXP`.
- Expansion path: `check_macro` identifies calls; `macro_expand` binds positional/keyword args, supports MRI extensions (`\0`, `NARG`, indexed args), and `macro_expand_body` performs token substitution, local label generation via `LOCAL`, `\@` global invocation count, `\+` instance count, and alternate syntax handling.
- Dependencies: `as.h`, `safe-ctype.h`, `sb.h`, `macro.h`, string-hash helpers, expression parser, listing hooks, and source-location/error routines.
- Integration role: tightly coupled to `read.c`, which invokes `define_macro`, `check_macro`, and `expand_irp` while feeding expanded text back into input scrubbing.
- Risks/study notes: many dialect flags (`flag_mri`, `flag_macro_alternate`, `flag_m68k_mri`, `LABELS_WITHOUT_COLONS`) alter parsing rules; correctness hinges on careful `sb` index arithmetic and temporary `input_line_pointer` swapping. Memory cleanup is mostly leak-check gated, so lifecycle assumptions matter.

## `sources/binutils-gdb/gas/macro.h`
- Purpose: public data model and API for macro processing.
- Important types: `enum formal_type` with optional/required/vararg; `formal_entry` stores formal name/default/actual plus index; negative indices `QUAL_INDEX`, `NARG_INDEX`, `LOCAL_INDEX` encode special MRI/local semantics. `macro_entry` holds body text, formals, formal hash, definition site, and invocation count.
- API surface: initialization/teardown (`macro_init`, `macro_end`), body capture (`buffer_and_nest`), definition/lookup/deletion (`define_macro`, `check_macro`, `delete_macro`), and `expand_irp`.
- Dependencies/integration: depends on `sb` and `htab_t`; shared by `read.c` and macro implementation. `macro_hash` and `macro_defined` are global integration points.
- Risks/study notes: `extern int macro_nest;` is declared here but not defined in the shown files, so expansion nesting is managed elsewhere. Consumers must understand the special negative formal indices.

## `sources/binutils-gdb/gas/messages.c`
- Purpose: centralized diagnostic/reporting layer for GAS warnings, errors, fatal exits, info messages, internal aborts, and crash signal handling.
- Important behavior: tracks `warning_count` and `error_count`; `identify()` prints the one-time `"Assembler messages:"` prefix, optionally prefixed by a file identity set through `set_identify_name`.
- Diagnostic APIs: `as_info*`, `as_warn*`, `as_tsktsk`, `as_bad*`, `as_fatal`, `as_abort`, plus range helpers `as_warn_value_out_of_range` and `as_bad_value_out_of_range`.
- Dependencies/integration: uses current source position from `as_where_top`, contextual dumps via `as_report_context`, listing hooks `listing_warning`/`listing_error`, output cleanup via `unlink_if_ordinary(out_file_name)`, and BFD-independent formatting.
- Crash handling: `signal_init` installs handlers for common fatal signals; `signal_crash` routes them into `as_abort` for cleaner bug reports.
- Risks/study notes: some behavior depends on global flags like `flag_no_information` and `flag_no_warnings`; `as_fatal` and `as_abort` terminate immediately, while `as_bad` allows assembly to continue but marks output invalid. Range reporting switches between decimal and hex formatting based on thresholds.

## `sources/binutils-gdb/gas/obj.h`
- Purpose: object-format abstraction layer for GAS backends.
- Important API: generic hooks like `obj_default_output_file_name`, symbol/relocation/string emission functions, optional `obj_read_begin_hook` and `obj_symbol_new_hook`.
- Key structure: `struct format_ops` is the main object-backend vtable, covering lifecycle (`begin`, `end`), symbol attribute accessors, file/symbol postprocessing hooks, stabs handling, ECOFF extension handling, and symbol-table adjustment.
- Dependencies/integration: ties the generic assembler to object-specific backends such as ELF, ECOFF, COFF, and a.out via exported `*_format_ops`; used during read, symbol handling, and final emission.
- Config/build role: `USE_EMULATIONS` exposes runtime-selected `this_format`; macros allow targets to override some hook declarations.
- Risks/study notes: this header defines a large compatibility contract. Backend mistakes in getter/setter or postprocessing callbacks can corrupt symbol semantics late in assembly.

## `sources/binutils-gdb/gas/output-file.c`
- Purpose: output BFD creation/finalization and shutdown sequencing for assembler state.
- `output_file_create`: rejects stdout, opens output BFD with `bfd_openw`, validates `TARGET_FORMAT`, sets object format and `TARGET_ARCH`/`TARGET_MACH`, and enables `BFD_TRADITIONAL_FORMAT` when requested.
- `output_file_close`: closes the BFD with either `bfd_close` or `bfd_close_all_done` depending on `flag_always_generate_output` and `had_errors()`, optionally unlinks output if `keep_it` is false, then tears down assembler subsystems in order (`md_end`, `obj_end`, `macro_end`, `expr_end`, `read_end`, `symbol_end`, `subsegs_end`).
- Leak-check path: `stash_frchain_obs` detaches fragment-chain obstacks from section info before BFD close and passes them to `subsegs_end`.
- Dependencies/integration: heavily tied to BFD, section/fragment metadata, error reporting, and subsystem lifecycle functions from across GAS.
- Risks/study notes: ordering is critical; `stdoutput` is nulled early to prevent recursive close/fatal loops. Cleanup side effects after `bfd_close` mean backend/state accesses must stop before teardown completes.

## `sources/binutils-gdb/gas/output-file.h`
- Purpose: minimal public interface for output file management.
- Exposes: `output_file_create`, `output_file_close`, and `output_file_append`.
- Integration role: lets higher-level driver code create/finalize the output artifact without depending on BFD internals.
- Risks/study notes: `output_file_append` is declared here but not implemented in the visible subset, so its behavior lives elsewhere.

## `sources/binutils-gdb/gas/po/POTFILES.in`
- Purpose: gettext extraction manifest listing source files whose translatable strings should populate GAS’s message catalog template.
- Contents: broad coverage of core GAS modules, target backends, object-format support, diagnostics, macro/listing/read paths, and newer features like SCFI/SFrame.
- Integration role: build/i18n tooling uses this to drive `xgettext` or equivalent extraction; inclusion of headers (`*.h`) indicates translatable strings/macros may live there too.
- Relevance to this subset: confirms files like `listing.h`, `macro.c`, `messages.c`, `read.c`, `remap.c`, and `sb.c` are part of the translation surface.
- Risks/study notes: if a source file with `_()` strings is omitted, translations silently drift incomplete; ordering is not semantic for runtime, but it matters for maintenance/auditing.

## `sources/binutils-gdb/gas/read.c`
- Purpose: main GAS front-end parser and pseudo-op engine. It initializes syntax state, reads scrubbed source buffers, handles labels/pseudo-ops/instructions/macros/includes, emits fragments/fixups, and coordinates debug/listing side effects.
- Important global/parser state: `input_line_pointer`, `lex_type[256]`, include-dir tables, `abs_section_offset`, `line_label`, `mri_common_symbol`, MRI alignment state, current `.func` names, optional bundle-lock state, deferred diagnostics, and pseudo-op hash `po_hash`.
- Core integration points:
  - `read_begin`/`read_end` initialize parser tables, stabs, MRI/bundle state, and cleanup.
  - `read_a_source_file` is the main loop: it drives input scrubbing, listing emission, macro expansion (`try_macro`), pseudo-op dispatch from `potable`, label handling, instruction assembly via `md_assemble`, and end-of-file cleanup.
  - `pobegin` merges target/object/portable/CFI pseudo-op tables with override rules.
- Major feature clusters:
  - Source parsing helpers: string/name readers, end-of-line scanners, temporary ILP swapping, whitespace/end-of-line handling.
  - Pseudo-ops: alignment, sections, symbols (`.comm`, `.lcomm`, `.set`, `.weakref`), data emitters (`cons`, `float_cons`, `stringer`, `.base64`, `.incbin`, LEB128), control flow (`.if*`, `.rept`, `.macro`, `.irp`), debug/source mapping (`.file`, `.linefile`, `.func`), bundle constraints, and reloc injection (`.reloc`).
  - Emission helpers: `emit_expr*`, `emit_leb128_expr`, `do_align`, `bss_alloc`, `do_org`, fixup creation, and absolute/BSS safety checks.
- Dependencies: nearly every assembler subsystem appears here: macros, listing, symbols, expr parsing, fragments/subsections, stabs/ECOFF/CodeView/DWARF hooks, input scrubbing, BFD section flags, target hooks (`md_*`, `tc_*`, `obj_*`), conditional assembly, and SCFI/ginsn support.
- Risks/study notes: this is highly stateful and dialect-sensitive. Many code paths depend on compile-time target macros and runtime flags (`flag_mri`, `NO_PSEUDO_DOT`, `flag_synth_cfi`, `HANDLE_BUNDLE`). The parser mutates the input buffer in place, so correctness often depends on restoring terminators/line pointers precisely. For study, trace `read_a_source_file`, `s_macro`/`try_macro`, `cons_worker`/`emit_expr_with_reloc`, and `s_space` as representative control/data emission paths.

## `sources/binutils-gdb/gas/read.h`
- Purpose: public parser/pseudo-op header for `read.c`.
- Important definitions: lexical bit flags (`LEX_NAME`, `LEX_BEGIN_NAME`, `LEX_EOS`, `LEX_EOL`), character classification macros (`is_name_beginner`, `is_end_of_stmt`, etc.), and whitespace skipping macros.
- Exposed parser state: `input_line_pointer`, `input_from_string`, `lex_type`, include directory tables, `abs_section_offset`, `line_label`, `mri_common_symbol`, `target_big_endian`, `original_case_string`.
- API surface: broad export of parsing helpers, expression/data emitters, include support, temporary ILP helpers, repeat/macro-related entry points, and nearly all portable pseudo-op handlers.
- Integration role: this is the central contract between the core parser and the rest of GAS/targets/backends; target code can call helpers or override behavior through macros defined around these APIs.
- Risks/study notes: many declarations are target-extension seams (`TC_PARSE_CONS_RETURN_TYPE`, `s_desc`, conditional target helpers). Consumers need to respect `input_line_pointer` lifetime rules and statement-ending semantics.

## `sources/binutils-gdb/gas/remap.c`
- Purpose: implements `-fdebug-prefix-map` support for debug-path rewriting.
- Data model: singly linked `debug_prefix_map` list storing old/new prefixes plus cached lengths.
- Key functions: `add_debug_prefix_map` parses `OLD=NEW`, fatal-errors on malformed input, and prepends a new mapping; `remap_debug_filename` applies the first matching prefix using `filename_ncmp` and returns newly allocated rewritten or original path.
- Dependencies/integration: uses GAS allocation/error helpers and `filenames.h` path-prefix comparison; intended for debug info emission paths that want reproducible or remapped source names.
- Risks/study notes: mappings are prepended, so later options take precedence. No normalization is done here; behavior depends on exact prefix matching semantics in `filename_ncmp`.

## `sources/binutils-gdb/gas/sb.c`
- Purpose: dynamic string-buffer implementation used heavily by macro parsing/expansion and scrubbed input assembly.
- Core operations: `sb_build`/`sb_new`/`sb_kill`, append helpers (`sb_add_char`, `sb_add_string`, `sb_add_buffer`, `sb_add_sb`), reset/terminate, and token-scanning helpers (`sb_skip_white`, `sb_skip_comma`).
- Important internal logic: `sb_check` grows capacity geometrically, with overflow guard via `as_fatal("string buffer overflow")`; buffers are not guaranteed stable during growth.
- Scrubbing integration: `sb_scrub_and_add_sb` feeds an `sb` through `do_scrub_chars` using the local `scrub_from_sb` callback, allowing preprocessor-style transformations to expand data before append.
- Dependencies: `as.h`, `sb.h`, scrubber functions from input scrubbing, and parser whitespace classification from `read.h` macros.
- Risks/study notes: callers must not retain `ptr->ptr` across growth. The scrub path relies on shared static state (`sb_to_scrub`, `scrub_position`), so it is not reentrant.

## `sources/binutils-gdb/gas/sb.h`
- Purpose: header for the `sb` string-buffer abstraction and scrubber insertion hooks.
- Important type: `struct sb { char *ptr; size_t len; size_t max; }`, a mutable heap-backed growable byte buffer with explicit length.
- Exposed operations: construction/destruction, appends, reset/terminate, whitespace/comma skipping, and `sb_scrub_and_add_sb`.
- Integration role: used prominently by macro capture/expansion, line buffering, and input substitution; also declares `enum expansion` plus `input_scrub_include_sb` for reinserting expanded text into the parser stream.
- Risks/study notes: the contract is intentionally simpler than obstacks but still manual; termination is explicit via `sb_terminate`, and consumers must treat `len` as authoritative rather than assuming NUL-termination mid-build.
