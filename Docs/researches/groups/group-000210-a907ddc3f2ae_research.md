## `sources/binutils-gdb/gas/flonum.h`
Purpose: public interface for GAS arbitrary-precision floating-point handling, representing values as `mantissa * 2^exponent` using `LITTLENUM_TYPE` chunks from `bignum.h`.

Important symbols/configuration: `FLONUM_STRUCT` stores `low/high/leader` digit pointers, base-`LITTLENUM_RADIX` `exponent`, and a `sign` field overloaded for normal sign plus NaN/Inf/QNaN/SNaN encodings. Exposes `flonum_positive_powers_of_ten[]`, `flonum_negative_powers_of_ten[]`, `table_size_of_flonum_powers_of_ten`, `atof_generic`, `flonum_copy`, `flonum_multip`, and `ERROR_EXPONENT_OVERFLOW`.

Dependencies/integration: depends on `bignum.h`; used by decimal-to-internal float parsing and arbitrary-precision arithmetic in the assembler.

Risks: `sign` is semantically overloaded beyond `'+'`/`'-'`; callers must honor the `leader==low-1` zero convention and pointer lifetime/ownership rules not expressed here.

Study notes: the power-of-ten tables are sparse-by-exponent (`10^(2^n)`) to avoid huge lookup tables for large decimal exponents.

## `sources/binutils-gdb/gas/frags.c`
Purpose: core frag allocator/manager for GAS variable-length output pieces, including growth, chaining, relaxation metadata, alignment, and fixed-offset reasoning.

Important symbols/configuration: `totalfrags`, `frag_init`, `frag_alloc`, `frag_grow`, `frag_new`, `frag_more`, `frag_var`, `frag_variant`, `frag_wane`, `frag_align`, `frag_align_pattern`, `frag_align_code`, `frag_now_fix[_octets]`, `frag_offset_fixed_p`, `frag_offset_ignore_align_p`, `frag_gtoffset_p`. `frag_alloc_check` rejects allocations in absolute/common sections.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `obstack.h`, globals like `frchain_now`, `frag_now`, `now_seg`, `absolute_section`, `text_section`, `mri_common_symbol`, listing state, and target hooks such as `TC_FRAG_INIT`. This is central to assembly emission and later relaxation.

Risks: correctness depends on exact obstack behavior and `fr_fix/fr_var/fr_offset` invariants; overflow checks exist but large-frag behavior remains delicate. `frag_offset_*` functions are conservative and encode assumptions about `rs_fill`/alignment frags only.

Study notes: `frag_new` finalizes the previous frag’s fixed size by subtracting caller-supplied variable tail capacity; `frag_var` reserves max tail bytes first, then converts the old frag into a relaxable record.

## `sources/binutils-gdb/gas/frags.h`
Purpose: frag data model and public API declarations for fragment-based output generation.

Important symbols/configuration: `struct frag` fields cover final/previous addresses, fixed and variable tail sizing (`fr_fix`, `fr_var`, `fr_offset`), relocation context (`fr_symbol`, `fr_opcode`), source location, relax state (`fr_type`, `fr_subtype`), optional CGEN/target/object-private payloads, and in-place data start `fr_literal[1]`. `SIZEOF_STRUCT_FRAG` is computed from `zero_address_frag.fr_literal`.

Dependencies/integration: relies on assembler-wide types/macros from `as.h`; shared with emitters, relaxers, listing, and target backends. Declares globals `frag_now`, `zero_address_frag`, `predefined_address_frag`.

Risks: bitfields and trailing-array layout are ABI-sensitive; `fr_literal[1]` is old-style flexible storage, so code must respect `SIZEOF_STRUCT_FRAG` rather than `sizeof(struct frag)` for allocation math.

Study notes: `frag_now->fr_fix` is explicitly invalid while building; callers should use `frag_now_fix()` or `frag_now_fix_octets()` instead.

## `sources/binutils-gdb/gas/gdbinit.in`
Purpose: GDB convenience script for debugging GAS.

Important symbols/configuration: adds source directories via `dir @srcdir@` and `dir .`; installs breakpoints on diagnostic helpers (`as_warn`, `as_bad`, `as_fatal`, `as_assert`, `as_abort`, `abort`); defines helper commands `pe`, `ps`, `pf` calling GAS-specific printers.

Dependencies/integration: assumes matching debug symbols and helper functions like `print_expr`, `print_symbol_value`, `print_fixup` exist in the built binary.

Risks: command helpers are not self-contained; if those printing helpers are absent, the script partially fails. `@srcdir@` requires configure substitution.

Study notes: useful as a debugging entrypoint for parse/fixup/expression work, not build/runtime logic.

## `sources/binutils-gdb/gas/gen-sframe.c`
Purpose: translates generated DWARF CFI/FDE data into GAS-emitted SFrame section contents, including version-3 encoding, per-function frame row synthesis, and size optimizations.

Important symbols/configuration: gated by `#ifdef support_sframe_p`; `SFRAME_FRE_TYPE_SELECTION_OPT` enables deferred optimization of FRE address size via custom `rs_sframe` frags. Core state includes `all_sframe_fdes`, `last_sframe_fde`, `sframe_ver_ops`. Major helpers: row/FDE alloc/free, dataword-size selection, `create_fre_start_addr_exp`, `create_func_info_exp`, output routines, translation context management, many `sframe_xlate_do_*` handlers for DWARF CFA ops, `create_sframe_all`, `output_sframe`.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `sframe.h`, `sframe-internal.h`, `gen-sframe.h`, `dw2gencfi.h`, `leb128.h`, frag APIs, symbol/expression machinery, target hooks/macros such as `sframe_get_abi_arch`, `sframe_ra_tracking_p`, `sframe_support_flex_fde_p`, and optional AArch64 extras.

Risks: translation is intentionally partial; unsupported or ambiguous CFI patterns disable SFrame generation with warnings. Architecture-specific special cases are numerous, especially s390x CFA offset encoding and AArch64 PAUTH/RA handling. The deferred frag encoding relies on symbolic composite expressions tagged with unusual ops (`O_absent`, `O_modulus`) for later fixup logic.

Study notes: this file is split into two phases: first, consume DWARF FDEs into internal `sframe_func_entry`/`sframe_row_entry` lists; second, serialize the final SFrame section with cross-subsection offsets and per-function FRE payloads.

## `sources/binutils-gdb/gas/gen-sframe.h`
Purpose: public declarations and internal data structures for SFrame generation.

Important symbols/configuration: `sframe_as_bad` suppresses hard errors when SFrames are merely opportunistic. Defines FRE location kinds (`NONE/REG/STACK`), invalid register marker, `struct sframe_row_entry`, `struct sframe_func_entry`, `struct sframe_xlate_ctx`, `enum sframe_xlate_err`, `sframe_get_abi_arch_callback`, `struct sframe_version_ops`, and `output_sframe`.

Dependencies/integration: ties DWARF FDE input (`struct fde_entry`) to SFrame output; used by `gen-sframe.c` and architecture hooks.

Risks: comments document semantic invariants not enforced by types, especially sticky bits (`mangled_ra_p`, `ra_undefined_p`) and `flex_p` meaning.

Study notes: `sframe_row_entry` is the key logical unit: one PC range plus enough CFA/FP/RA recovery state for stack tracing.

## `sources/binutils-gdb/gas/ginsn.c`
Purpose: implements GAS generic instruction (`ginsn`) creation, bookkeeping, printing, CFG construction, and SCFI-driven post-processing.

Important symbols/configuration: compiled only under `TARGET_USE_GINSN`; factories like `ginsn_new_*`, metadata setters/getters, label-to-ginsn map helpers, CFG helpers (`gcfg_build`, `gcfg_cleanup`, `gcfg_print`, `gcfg_get_bbs_in_prog_order`), and function-scope lifecycle APIs (`ginsn_data_begin`, `ginsn_data_end`, `ginsn_frob_label`). SCFI integration happens via `ginsn_pass_execute_scfi` and `scfi_emit_dw2cfi`.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `ginsn.h`, `scfi.h`, `frchain_now->frch_ginsn_data`, string hash helpers, listing infrastructure, and source-location helper `as_where`. Targets are expected to emit correct jump/call/return ginsns for CFG accuracy.

Risks: CFG creation is intentionally conservative and rejects indirect jumps for SCFI (`gcfg_apt_p = false`). There is a likely cleanup bug in `gbb_cleanup`: `if (!bbp && !*bbp)` should almost certainly be `if (!bbp || !*bbp)`. Missing local jump labels degrade CFG with warnings. Unreachable-code warnings assume a prior reachability pass.

Study notes: the model treats user labels as explicit `GINSN_TYPE_SYMBOL` nodes to simplify CFG splitting; blocks are formed by recursive traversal following local conditional/unconditional branches.

## `sources/binutils-gdb/gas/ginsn.h`
Purpose: type definitions and API for GAS generic instruction IR and control-flow graph structures.

Important symbols/configuration: `enum ginsn_gen_mode`, `_GINSN_TYPES`, operand kinds, flags (`GINSN_F_FUNC_MARKER`, `GINSN_F_INSN_REAL`, `GINSN_F_USER_LABEL`), core structs `ginsn`, `frch_ginsn_data`, `gbb`, `gedge`, `gcfg`, and iteration macros `bb_for_each_insn`, `bb_for_each_edge`, `cfg_for_each_bb`.

Dependencies/integration: depends on `as.h`; references `scfi_opS`/`scfi_stateS`; shared between target backends generating ginsns and passes consuming them.

Risks: semantics of `sym` differ by ginsn type; callers must distinguish instruction-end marker symbols from user-label symbols. CFG correctness depends on target-generated ginsn streams matching control flow exactly.

Study notes: the IR is intentionally simple: at most two sources, one destination, enough for analysis/synthesized CFI rather than full instruction semantics.

## `sources/binutils-gdb/gas/hash.c`
Purpose: small GAS wrappers/helpers around libiberty hash tables for string-keyed tuples.

Important symbols/configuration: `hash_string_tuple`, `eq_string_tuple`, `htab_insert`, `htab_print_statistics`.

Dependencies/integration: depends on `as.h` for `htab_t`, `hashval_t`, IO, and allocation hooks. Backing tuple type is defined in `hash.h`.

Risks: `htab_insert` returns the pre-existing slot pointer rather than the inserted slot on duplicates; callers must understand that `NULL` means insertion happened. Replacement uses `htab->del_f` if present.

Study notes: this file is thin glue; most consumer ergonomics live in the inline helpers in `hash.h`.

## `sources/binutils-gdb/gas/hash.h`
Purpose: string-keyed hash-table tuple type and inline convenience wrappers.

Important symbols/configuration: `struct string_tuple { const char *key; intptr_t value; }`, `string_tuple_alloc`, lookup helpers (`str_hash_find`, `str_hash_find_int`, `str_hash_find_n`), deletion, insertion, and `str_htab_create`.

Dependencies/integration: relies on generic `htab_*` APIs and GAS allocators like `notes_calloc`, `XNEWVEC`.

Risks: values are stored as `intptr_t`, so pointer/integer reinterpretation is pervasive; `str_hash_find_n` allocates a temporary buffer for every lookup; keys are stored by pointer, not copied, except when callers explicitly duplicate.

Study notes: `str_htab_create()` hardcodes an initial size of 16 and `notes_calloc` allocation, matching GAS note-lifetime patterns.

## `sources/binutils-gdb/gas/input-file.c`
Purpose: OS-facing raw input reader for source files, handling file open/close, buffer reads, include-state push/pop, optional preprocessing, and multibyte warnings.

Important symbols/configuration: global `preprocess`, fixed `BUFFER_SIZE` (`32*1024`), module state `f_in`/`file_name`, saved include state struct, `input_file_open`, `input_file_give_next_buffer`, `input_file_push/pop`. Leading `#NO_APP`/`#APP` comment markers can override preprocessing.

Dependencies/integration: depends on `as.h`, `input-file.h`, `safe-ctype.h`, app preprocessor hooks (`app_push/pop`, `do_scrub_chars`), multibyte scan helpers, line-comment configuration, and assembler diagnostics.

Risks: module uses static state, so it is not reentrant/thread-safe. `input_file_open` peeks at the first line to infer APP/NO_APP behavior, which subtly depends on `line_comment_chars` and newline availability.

Study notes: this layer deliberately only reads raw bytes/chunks; line assembly, include nesting behavior, and logical file/line tracking live in `input-scrub.c`.

## `sources/binutils-gdb/gas/input-file.h`
Purpose: public interface for low-level source-file reading.

Important symbols/configuration: documents the lifecycle and declares `input_file_begin/end`, `input_file_buffer_size`, `input_file_open`, `input_file_give_next_buffer`, `input_file_push/pop`, `input_file_close`.

Dependencies/integration: used by the scrubber layer and possibly include handling.

Risks: header comments describe contract more strongly than types do; `input_file_push/pop` traffic in raw `char *` opaque state.

Study notes: this is a narrow portability boundary; OS-specific behavior is intended to stay in `input-file.c`.

## `sources/binutils-gdb/gas/input-scrub.c`
Purpose: converts raw/preprocessed input into line-oriented sanitized buffers, manages include/macro expansion stacks, tracks physical/logical file/line positions, and provides context for diagnostics/listing.

Important symbols/configuration: buffer sentinels `BEFORE_STRING`/`AFTER_STRING`, partial-line carry state, `sb`-based macro expansion state, `input_scrub_begin/end/new_file/include_file/include_sb/next_buffer`, line tracking (`physical_input_*`, `logical_input_*`, `is_linefile`), and location helpers `as_where[_physical/_top]`, `new_logical_line_flags`, `as_report_context`.

Dependencies/integration: depends on `as.h`, `filenames.h`, `input-file.h`, `sb.h`, `listing.h`, macro/conditional machinery (`cond_finish_check`, `md_macro_start/end`), and the scrubber started via `do_scrub_begin`.

Risks: many intertwined states (file stack, macro stack, app expansion mode, logical vs physical lines); errors here would misattribute diagnostics or corrupt source buffering. Uses `size_t sb_index = -1` sentinel, which works but is easy to mishandle.

Study notes: key behavior is “whole lines only”: partial trailing lines are retained between fills, and EOF without newline is normalized with an inserted newline plus warning.

## `sources/binutils-gdb/gas/itbl-lex-wrapper.c`
Purpose: wrapper to include generated Flex lexer with `as.h` forced first.

Important symbols/configuration: just `#include "as.h"` then `#include "itbl-lex.c"`.

Dependencies/integration: protects generated lexer compilation from header ordering issues, especially `config.h`-driven settings.

Risks: directly includes generated C source, so build depends on that file being present and compatible.

Study notes: purely build glue; no runtime logic of its own.

## `sources/binutils-gdb/gas/itbl-lex.h`
Purpose: minimal declarations for instruction-table lex/yacc components.

Important symbols/configuration: `insntbl_line`, `yyparse`, `yylex`.

Dependencies/integration: consumed by instruction-table parser support.

Risks: intentionally exposes parser globals/functions without namespacing.

Study notes: small interface for the legacy parser toolchain.

## `sources/binutils-gdb/gas/itbl-ops.c`
Purpose: dynamic instruction/register table support for parsing ASCII instruction-table specs and using them to assemble/disassemble processor-specific instructions.

Important symbols/configuration: internal structs `itbl_range`, `itbl_field`, `itbl_entry`; parser entrypoints `itbl_parse`, `itbl_add_reg`, `itbl_add_insn`, `itbl_add_operand`; runtime helpers `itbl_init`, `itbl_get_*`, `itbl_assemble`, `itbl_disassemble`. Static registry `entries[e_nprocs][e_ntypes]` and `itbl_num_opcodes`.

Dependencies/integration: depends on `as.h`, `itbl-ops.h`, generated parser header `<itbl-parse.h>`, and in non-standalone mode the assembler opcode table macros/types (`ITBL_OPCODE_STRUCT`, `ITBL_OPCODES`, `ITBL_NUM_OPCODES`, `symbol_create`, `symbol_table_insert`, `reg_section`, `zero_address_frag`).

Risks: parser/runtime are permissive and string-based; operand parsing via `itbl_get_field` is simplistic. Memory ownership is mostly one-way with few frees. `apply_range`/`extract_range` assume 32-bit masks (`0xffffffff`) even though `ITBL_TYPE` is configurable, which may constrain extensibility.

Study notes: `append_insns_as_macros` bridges parsed entries into the normal GAS opcode table, treating dynamically-defined instructions like macros/opcodes depending on configuration.

## `sources/binutils-gdb/gas/itbl-ops.h`
Purpose: public interface and defaults for dynamic instruction-table support.

Important symbols/configuration: optional `itbl-cpu.h`, fallback macros for processor count/bit positions/instruction typing and processor encode/decode, enums `e_type` and `e_processor`, exported APIs for parsing, lookup, assemble/disassemble, and parser callbacks.

Dependencies/integration: shared by parser, assembler integration, and possibly target-specific ITBL CPU headers.

Risks: many defaults are no-ops (`ITBL_DECODE_PNUM`, `ITBL_ENCODE_PNUM`, `ITBL_IS_INSN`), so meaningful behavior depends heavily on target overrides.

Study notes: the API supports both standalone-ish parsing and integration into GAS opcode infrastructure.

## `sources/binutils-gdb/gas/listing.c`
Purpose: implements assembly listing generation: per-line source/data association, pagination, diagnostics embedding, source rereading, and symbol table dumps.

Important symbols/configuration: active only when `NO_LISTING` is not defined. Core structures are `file_info_struct`, `list_info_struct`, `list_message`; state includes listing dimensions (`listing_lhs_width`, `paper_width`, `paper_height`), file caches, and page/title/subtitle tracking. Key APIs: `listing_newline`, `listing_override_tail`, `listing_prev_line`, `listing_print`, `listing_file`, `listing_eject`, `listing_list`, `listing_psize`, `listing_title`, `listing_source_line`, `listing_source_file`.

Dependencies/integration: depends on `as.h`, `filenames.h`, `safe-ctype.h`, `input-file.h`, `subsegs.h`, `bfdver.h`, frag/listing linkage (`frag_now`, `frag_new`, `frag_wane`, `frag->line`), source-location helpers, and symbol-table traversal.

Risks: listing works by attaching frags to source lines, so late/section-crossing emissions are approximated and require hacks like `listing_override_tail`. Complex interaction with debug sections, stdin buffering, HLL source interleaving, and continuation lines makes misassociation possible.

Study notes: the file mixes collection and rendering. During parsing, `listing_newline` inserts tiny frags to mark source boundaries; after assembly, rendering walks those markers, rereads source files, and reconstructs emitted bytes from frag chains.
