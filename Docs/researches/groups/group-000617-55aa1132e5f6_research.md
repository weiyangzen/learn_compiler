## `sources/binutils-gdb/sim/igen/gen-idecode.c`
- Purpose: emits the generated instruction decoder body, either as lookup tables or switch/goto-switch code, plus post-decode validation logic and the public `issue` function signature/body.
- Important symbols: `print_idecode_table`, `print_idecode_switch`, `print_idecode_lookups`, `print_idecode_body`, `print_idecode_validate`, `print_idecode_issue_function_header`, and `print_idecode_globals`. `idecode_table_entry` uses `shift`, `mask`, `value`, and `function_or_table` to encode either a subtable edge or a leaf semantic target.
- Dependencies/config: driven heavily by global `options` (`gen.code`, `gen.icache`, `gen.slot_verification`, `gen.delayed_branch`, `insn_bit_size`, `hi_bit_nr`), `gen_entry` trees from `gen.c`, and call-signature helpers from `gen-icache.h`/`gen-semantics.h`. It emits target-side macro references such as `EXTRACTED*`, `MASK*`, `IMEM*_IMMED`, `WITH_RESERVED_BITS`, `IS_FP_AVAILABLE`, and `IS_WRONG_SLOT`.
- Integration role: this is the decoder-side code generator used by `igen.c` when producing `idecode.[hc]`; it bridges parsed decode trees to actual C control flow and leaf semantic/icache calls.
- Risks/study notes: many paths are generator-mode-specific, so `generate_jumps`, boolean opcode handling, and multiword prefetching are the key branches to trace. The code assumes tree invariants aggressively via `ASSERT`; breakage in tree construction will surface here late. Validation logic only checks bits not guaranteed by decode paths, so understanding `opcode_paths` provenance is important.

## `sources/binutils-gdb/sim/igen/gen-idecode.h`
- Purpose: public interface for idecode code emission.
- Important symbols: declarations for `print_idecode_issue_function_header`, `print_idecode_globals`, `print_idecode_lookups`, `print_idecode_body`, and `print_idecode_validate`.
- Dependencies/config: exposes `lf`, `gen_entry`, `cache_entry`, `insn_entry`, and `insn_opcodes` types from other generator/parser headers.
- Integration role: included by `igen.c` and `gen-semantics.c` so decode generation and semantic validation share the same entry points.
- Risks/study notes: the header is thin; the key detail is that validation is treated as part of decode, not semantic execution alone.

## `sources/binutils-gdb/sim/igen/gen-itable.c`
- Purpose: generates a static metadata table for all instructions, plus enums and name arrays for flags, options, and processors.
- Important symbols: `gen_itable_h`, `gen_itable_c`, `itable_print_enum`, `itable_print_names`, `itable_h_insn`, `itable_c_insn`, and local `itable_info` size tracking.
- Dependencies/config: walks `insn_table` via `insn_table_traverse_insn`, uses `filter_*` iteration, and depends on `options.module.itable.prefix` for symbol naming and macro aliases.
- Integration role: creates the profiling/trace/metadata backing used elsewhere through `MY_INDEX` and `itable[...]` lookups.
- Risks/study notes: enum/name emission assumes stable filter iteration order. The generated fixed-size `flag[]`, `option[]`, and `processor[]` arrays intentionally append a dummy element to avoid zero-sized initializers.

## `sources/binutils-gdb/sim/igen/gen-itable.h`
- Purpose: interface for emitting instruction-table metadata files.
- Important symbols: `gen_itable_h` and `gen_itable_c`.
- Dependencies/config: requires `lf` and `insn_table`.
- Integration role: consumed by `igen.c` output dispatch for `-t`.
- Risks/study notes: no logic here; real behavior is entirely in `gen-itable.c`.

## `sources/binutils-gdb/sim/igen/gen-model.c`
- Purpose: placeholder generator for model-related output.
- Important symbols: `gen_model_h` and `gen_model_c`, both delegating to `lf_print__this_file_is_empty`.
- Dependencies/config: includes parser headers but currently ignores the `insn_table`.
- Integration role: satisfies the `-m` output path in `igen.c` without generating substantive model code.
- Risks/study notes: explicit “suffering bit rot” markers indicate this path is intentionally unimplemented/stale.

## `sources/binutils-gdb/sim/igen/gen-model.h`
- Purpose: declares the model generator stubs.
- Important symbols: `gen_model_h`, `gen_model_c`.
- Dependencies/config: uses `lf` and `insn_table`.
- Integration role: lets `igen.c` compile while model generation remains a stub.
- Risks/study notes: header stability hides that the implementation is effectively disabled.

## `sources/binutils-gdb/sim/igen/gen-semantics.c`
- Purpose: emits per-instruction semantic function declarations/definitions and shared invalid-instruction dispatch code.
- Important symbols: `print_semantic_function_header`, `print_semantic_declaration`, `print_semantic_definition`, `print_semantic_body`, `print_idecode_invalid`, `print_c_semantic`.
- Dependencies/config: depends on `options.gen.icache`, `options.gen.direct_access`, `options.gen.nia`, `options.gen.delayed_branch`, `options.gen.zero_reg`, and `options.module.*` prefixes. It calls into `gen-idecode` for validation and `gen-icache` for field extraction/cache wiring.
- Integration role: this is the core execution-code emitter; decode leaves generated by `gen-idecode.c` ultimately land in these functions or their icache variants.
- Risks/study notes: semantic code blocks are emitted without indentation on purpose to preserve source-column diagnostics from original `.igen` inputs. The `nia` computation and conditional-issue wrapping are major architecture-dependent behaviors to inspect first.

## `sources/binutils-gdb/sim/igen/gen-semantics.h`
- Purpose: interface for semantic code generation and invalid-type classification.
- Important symbols: `print_semantic_declaration`, `print_semantic_definition`, `print_semantic_body`, `print_idecode_invalid`, and `invalid_type` with `invalid_illegal`, `invalid_fp_unavailable`, `invalid_wrong_slot`.
- Dependencies/config: references parsed instruction/opcode/cache types.
- Integration role: shared between semantic emission, icache generation, and idecode validation/error paths.
- Risks/study notes: `invalid_type` is the contract tying decode-time checks to either semantic or icache fallback handlers.

## `sources/binutils-gdb/sim/igen/gen-support.c`
- Purpose: emits support/helper function declarations and definitions referenced by generated semantic code.
- Important symbols: `gen_support_h`, `gen_support_c`, `print_support_function_name`, `support_h_function`, `support_c_function`.
- Dependencies/config: uses `function_entry` records parsed from instruction tables, along with `options.gen.smp`, `options.gen.delayed_branch`, and module prefixes for namespace remapping.
- Integration role: generates glue macros like `SD`, `CPU`, `CIA`, `SD_`, and exposes helper functions to the generated simulator modules.
- Risks/study notes: internal functions are emitted with semantic-style signatures and are required to longjmp/abort rather than return normally; the generator enforces this with a fallback `sim_engine_abort`. Namespace remapping for prefixed builds is done with preprocessor aliases, which can complicate debugging.

## `sources/binutils-gdb/sim/igen/gen-support.h`
- Purpose: interface for support-code generation.
- Important symbols: `gen_support_h`, `gen_support_c`.
- Dependencies/config: requires `lf` and `insn_table`.
- Integration role: used by `igen.c` for `-f` outputs.
- Risks/study notes: no independent logic.

## `sources/binutils-gdb/sim/igen/gen.c`
- Purpose: constructs and expands the internal decode tree (`gen_table` / `gen_entry`) from parsed instructions and decode rules, then derives the unique semantic-function list.
- Important symbols: comparison helpers (`insn_field_cmp`, `insn_word_cmp`, `opcode_bits_cmp`), tree builders (`make_gen_tables`, `gen_entry_expand_insns`, `gen_entry_find_opcode_field`, `gen_entry_expand_opcode`), traversal (`gen_entry_traverse_tree`, `gen_entry_depth`), and semantic collection (`gen_tables_expand_semantics`).
- Dependencies/config: depends on parsed `insn_table`, `decode_table`, global `options.decode.*`, `options.trace.*`, `options.gen.multi_sim`, and model/filter data. It uses decode-rule metadata like `with_duplicates`, `with_combine`, `gen`, `paths`, and conditional masks.
- Integration role: this is the central normalization pass between loaders (`ld-*.c`) and emitters (`gen-*.c`). All generated code quality depends on the correctness of this tree expansion.
- Risks/study notes: duplicate detection/merging rules are subtle and order-sensitive. Conditional field expansion can fail if a referenced field has not already been forced into an opcode path. Illegal instruction padding for array/goto/padded-switch generation is injected here, not in the emitters.

## `sources/binutils-gdb/sim/igen/gen.h`
- Purpose: defines the generator’s in-memory IR for decode paths, expanded opcode bits, instruction lists, and generated tables, plus shared generator helper declarations.
- Important symbols: `opcode_field`, `opcode_bits`, `insn_opcodes`, `insn_list`, `gen_entry`, `gen_list`, `gen_table`, `gen_entry_handler`, `function_decl_type`, `lf_function_name_prefixes`.
- Dependencies/config: references parser-layer types from `ld-insn.h` and `ld-decode.h`, and declares naming/signature helpers implemented in `igen.c`.
- Integration role: shared contract across all generator phases.
- Risks/study notes: `gen_entry` serves simultaneously as table node and table entry, so fields like `opcode`, `entries`, `parent`, and `combined_parent` must be read in context.

## `sources/binutils-gdb/sim/igen/igen.c`
- Purpose: main driver and CLI for the generator; also implements common naming/signature/trace/include emission helpers used across modules.
- Important symbols: `main`, `do_gen`, `print_semantic_function_formal/actual/type`, `print_icache_function_formal/actual/type`, `print_function_name`, `print_my_defines`, `print_itrace`, `print_include*`, and output routines like `gen_semantics_h/c`, `gen_icache_h/c`, `gen_idecode_h/c`, `gen_run_c`.
- Dependencies/config: orchestrates `load_insn_table`, `load_decode_table`, `load_cache_table`, `make_gen_tables`, and all `gen-*` emitters. The `-G`, `-P`, `-S`, `-W`, `-M`, `-F`, `-N`, and output-selector options all mutate global `options`.
- Integration role: this is the executable entrypoint and the repository’s naming/signature policy center. Other generator modules rely on its helper routines instead of duplicating C signature logic.
- Risks/study notes: option parsing contains backward-compatibility aliases and some brittle string handling. Several code paths explicitly admit bit-rot, especially icache/jump-engine combinations. `-x` expansion is lazily triggered for some outputs, so generation order matters.

## `sources/binutils-gdb/sim/igen/igen.h`
- Purpose: declares the global configuration model for the entire generator and provides `INIT_OPTIONS()`.
- Important symbols: `igen_code`, `igen_nia`, `igen_gen_options`, `igen_trace_options`, `igen_module_options`, `igen_decode_options`, `igen_warn_options`, `igen_options`, and global `options`.
- Dependencies/config: encodes module prefix/suffix naming, decode overrides, SMP/icache/multi-sim behavior, warning policy, and filters.
- Integration role: every loader and emitter reads `options`; this header is the shared control plane.
- Risks/study notes: `INIT_OPTIONS()` copies global prefix/suffix settings into module-specific names, so later prefix overrides may intentionally cascade. Many booleans are plain `int`, and warning defaults are initialized via `memset(..., -1, ...)`, which relies on truthy semantics.

## `sources/binutils-gdb/sim/igen/ld-cache.c`
- Purpose: loads legacy standalone cache-rule tables into `cache_entry` lists.
- Important symbols: `load_cache_table`, local enum field indexes, and `cache_type_map`.
- Dependencies/config: uses the generic `table_*` reader, `filter_parse`, and `name2i`; stores results in the `cache_entry` structure defined in `ld-insn.h`.
- Integration role: optional input path consumed by `igen.c -k` and attached to the loaded ISA for later icache/semantic generation.
- Risks/study notes: the expression field concatenates trailing columns with `" : "`, so input formatting beyond the fixed header is preserved loosely rather than structurally parsed.

## `sources/binutils-gdb/sim/igen/ld-cache.h`
- Purpose: documents and declares the legacy cache-table loader.
- Important symbols: `load_cache_table`.
- Dependencies/config: comments define semantics of `scratch`, `cache`, and `compute` entries and explain how extraction expressions map source fields to cached/derived values.
- Integration role: acts as the format reference for standalone cache files.
- Risks/study notes: comments make clear this path is for backward compatibility only; primary cache handling also exists inline in instruction tables.

## `sources/binutils-gdb/sim/igen/ld-decode.c`
- Purpose: parses decode-rule tables into `decode_table` linked lists and provides debug dumping/helpers.
- Important symbols: `load_decode_table`, `decode_table_max_word_nr`, `set_bits`, `dump_decode_rule`, and the various `name_map` tables for rule types/generation modes/options.
- Dependencies/config: respects global overrides from `options.decode.*` and bit-layout config from `options.hi_bit_nr` / `options.insn_bit_size`. It parses rule paths, conditional masks/values, forced ranges, model/format filters, and boolean constants.
- Integration role: supplies the rule set consumed by `gen.c` to build the decode tree.
- Risks/study notes: `decode_search_type` exists in the struct/header, but this loader currently does not parse a search mode, so behavior is effectively whatever zero/default means unless set elsewhere. Path parsing builds reversed parent-linked chains with an extra root node, which matters when matching in `gen.c`.

## `sources/binutils-gdb/sim/igen/ld-decode.h`
- Purpose: defines the decode-rule file format and in-memory representation.
- Important symbols: `decode_special_type`, `decode_gen_type`, `decode_cond`, `decode_path`, `decode_path_list`, `decode_search_type`, `decode_table`, field-index enums, and loader/dump declarations.
- Dependencies/config: tightly coupled to `max_insn_bit_size` and global bit numbering conventions.
- Integration role: schema contract between decode-table text inputs, `ld-decode.c`, and `gen.c`.
- Risks/study notes: comments document more capabilities than the current loader visibly implements, so treat the header as aspirational in some areas.

## `sources/binutils-gdb/sim/igen/ld-insn.c`
- Purpose: parses the instruction-table DSL into `insn_table`, including instruction formats, conditionals, models, helper functions, cache rules, mnemonics, includes, and options.
- Important symbols: `load_insn_table`, `parse_insn_word`, `parse_insn_words`, `parse_option_record`, `parse_function_record`, `parse_insn_model_record`, `parse_insn_mnemonic_record`, `print_insn_words`, plus traversal and extensive dump helpers.
- Dependencies/config: heavily uses `table_*`, `filter_*`, and global `options` for width/bit-number interpretation, filtering, warning policy, and multi-sim behavior. It also attaches cache entries and model metadata that later generators consume.
- Integration role: this is the primary front-end parser for the `.igen` instruction description language; everything downstream relies on the exact structures it builds.
- Risks/study notes: parsing is permissive but stateful. Conditional field references are resolved after all words are parsed, and mismatched widths or forward references are rejected. Old and new record formats coexist, which increases ambiguity and maintenance cost.

## `sources/binutils-gdb/sim/igen/ld-insn.h`
- Purpose: defines the instruction-table DSL schema, parsed AST/data structures, and traversal/debug APIs.
- Important symbols: record-field enums, `function_entry`, `cache_entry`, model structs, `insn_field_cond`, `insn_field_entry`, `insn_bit_entry`, `insn_word_entry`, `insn_model_entry`, `insn_mnemonic_entry`, `insn_entry`, `insn_table`, and traversal/printing declarations.
- Dependencies/config: uses `insn_uint` as `uint64_t`, `max_insn_bit_size`, `filter`, `line_ref`, and `table_entry`.
- Integration role: foundational parser-layer contract used by loaders and all generators.
- Risks/study notes: many downstream algorithms depend on subtle invariants here, especially `bit[]` population, linked field ordering, `processors`/`model[]` population, and the distinction between pseudo-instructions (`nr_words == 0`) and real instructions.
