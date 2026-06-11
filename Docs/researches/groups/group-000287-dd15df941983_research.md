## `sources/binutils-gdb/gdb/buildsym.c`
- Purpose: implements `buildsym_compunit`, the mutable builder that turns debug-reader events into GDB `compunit_symtab`, per-subfile line tables, and a shared `blockvector`.
- Important symbols:
  - `pending_block`: singly linked list node used until final `blockvector` assembly.
  - `finish_block_internal`: central block finalizer; builds `block`/`global_block`, installs symbol dictionaries, infers missing function parameter types from argument symbols, patches bad ranges, wires superblocks, and attaches `using` directives.
  - `make_blockvector`: copies pending blocks into final order, optionally builds an `addrmap_fixed` for non-contiguous blocks, and validates sort order.
  - `start_subfile`, `record_line`, `watch_main_source_file_lossage`: manage per-source-file identity, line tables, and a recovery path when debug info names the main file inconsistently.
  - `end_compunit_symtab_*`: two-phase finalization allowing callers to inspect/modify the static block before the CU is fully committed.
- Dependencies/configuration: depends heavily on GDB symbol/runtime infrastructure (`objfile`, `symtab`, `block`, `dictionary`, `macrotab`, `complaints`, `gdbarch`), and on obstack allocation for lifetime management tied to the objfile.
- Integration role: this is the bridge between symbol readers and GDB’s internal lookup structures; it also handles expandable dictionaries for reopenable/type-only symtabs.
- Risks:
  - Ordering assumptions are delicate: pending blocks are reverse-copied, later sorted for reordered executables, and depend on stable ordering for inline caller/callee relationships.
  - Multiple silent repair paths (`complaint` + patching bad ranges, aliasing main subfile) indicate GDB tolerates malformed debug info; correctness can degrade quietly rather than fail hard.
  - `record_line` deletes same-PC empty lines before end-of-sequence markers; that improves breakpoint semantics but intentionally drops some source locations.
- Study notes: trace lifecycle in this order: constructor -> `start_subfile`/symbol accumulation -> `push_context`/`pop_context` -> `end_compunit_symtab_get_static_block` -> `end_compunit_symtab_from_static_block`. The `augment_type_symtab` path is separate and only appends file/global symbols into existing expandable blocks.

## `sources/binutils-gdb/gdb/buildsym.h`
- Purpose: declares the symbol-table builder API used by symbol readers.
- Important symbols/configuration:
  - `subfile`: per-source-file accumulator with `name`, stable `name_for_id`, pending `line_vector_entries`, deduced `language`, and eventual `symtab`.
  - `linetable_entry_flag` / `linetable_entry_flags`: bitflags for statement/prologue/epilogue markers.
  - `buildsym_compunit`: stateful builder owning pending symbols, subfiles, lexical contexts, macros, and block assembly state.
  - `lexical_context`: snapshot of locals/using-directives/pending-block head when entering a scope; restored by `pop_context`.
  - public accessors expose the mutable symbol vectors and using-directive lists so readers can append directly.
- Dependencies: pulls in `block.h`, `symtab.h`, `addrmap.h`, obstack support, and forward declarations for `objfile`, `symbol`, `compunit_symtab`, `dynamic_prop`.
- Integration role: this header defines the contract between format-specific readers and generic symbol construction; it also documents the expandable/reopenable symtab model.
- Risks:
  - Callers mutate internal vectors directly via accessors, so ordering and ownership rules are external discipline rather than enforced invariants.
  - Reopened compunits use `m_compunit_symtab` without `m_owned_compunit_symtab`; misuse would blur ownership/lifetime expectations.
- Study notes: the header explains the intended granularity well: subfiles share one CU/blockvector, while symbols are staged in `m_local_symbols`, `m_file_symbols`, and `m_global_symbols`.

## `sources/binutils-gdb/gdb/c-exp.h`
- Purpose: declares C-family expression operation nodes, especially string/Objective-C/OpenCL-specific evaluation behavior.
- Important symbols:
  - `c_string_operation`: evaluates `OP_STRING`, storing `(c_string_type_values, vector<string>)`.
  - Objective-C nodes: `objc_nsstring_operation`, `objc_selector_operation`, `objc_msgcall_operation`.
  - OpenCL helpers: `opencl_cast_type_operation`, templated `opencl_binop_operation`, specialized assign/relop aliases, `opencl_structop_operation`, logical binop/not, ternary conditional.
  - External evaluators: `opencl_value_cast`, `eval_opencl_assign`, `opencl_relop`, `opencl_logical_not`.
- Dependencies: relies on the expression operation framework from `expop.h`, Objective-C language support, and the generic `value`/`expression` APIs.
- Integration role: parser output can instantiate these operation classes directly; each node encapsulates opcode identity plus custom evaluation semantics.
- Risks:
  - `opencl_binop_operation` evaluates RHS using `lhs->type()` as expected type; that coupling is intentional but language-specific and easy to overlook when debugging type coercions.
  - Only declarations are present here; behavior for several nodes depends on out-of-line implementations not shown.
- Study notes: useful as a map of which opcodes need custom C/OpenCL/ObjC handling instead of generic expression evaluation.

## `sources/binutils-gdb/gdb/c-lang.c`
- Purpose: implements core C-family language services: character/string classification, string extraction, C string literal evaluation, and registration of language definitions for C/C++/ASM/minimal.
- Important symbols:
  - `charset_for_string_type` and `classify_type`: map type names/widths to `c_string_type` and encoding names.
  - `language_defn::printchar` / `printstr`: emit language-appropriate prefixes (`L`, `u`, `U`) and delegate actual character/string printing.
  - `c_get_string`: reads string data from a `value`, either from in-memory contents or inferior memory, with array-bound/flexible-array special handling.
  - Escape conversion helpers: `convert_ucn`, `convert_octal`, `convert_hex`, `convert_escape`, `parse_one_string`.
  - `expr::c_string_operation::evaluate`: converts parser-collected string fragments into either scalar char constants or string/array values.
  - Language classes: `c_language`, `cplus_language`, `asm_language`, `minimal_language`.
- Dependencies: broad dependency surface across types, expressions, inferior memory access, demangling, C++ ABI support, printing, and charsets.
- Integration role: central language plugin implementation for multiple front-end behaviors: printing, type catalogs, name canonicalization, RTTI-related language hooks, and parser-produced literal evaluation.
- Risks:
  - `classify_type` depends on typedef names like `wchar_t`, `char16_t`, `char32_t`; that is pragmatic but name-based.
  - `c_get_string` preserves historical “ignore declared bound when explicit length requested” behavior for struct-hack/flexible array cases; correctness depends on callers understanding that exception.
  - `convert_escape` only handles a subset of escapes shown here; unsupported cases are presumably handled elsewhere or left literal.
- Study notes: this file mixes general language registration with literal/string mechanics. For understanding expression literals, focus on `parse_one_string` and `c_string_operation::evaluate`; for language identity/hooks, focus on the `*_language` classes.

## `sources/binutils-gdb/gdb/c-lang.h`
- Purpose: declares the public C-language support interface used across parsing, type printing, value printing, and varobj support.
- Important symbols/configuration:
  - `c_string_type_values` / `c_string_type`: compact encoding of string-vs-char and width (`C_STRING`, `C_WIDE_STRING`, `C_CHAR_16`, etc.).
  - Parser entry points: `c_parse`, `c_parse_escape`.
  - Printing/value APIs: `c_print_type`, `c_value_print_inner`, `c_value_print`, `c_printchar`, `c_language_arch_info`.
  - C++-adjacent helpers declared here: `cp_print_class_memberptr`, `cp_print_value_fields`, vtable-name helpers.
  - `c_is_string_type_p`, `c_textual_element_type`, `c_canonicalize_name`.
- Dependencies: includes compile support, `value.h`, enum-flags support, and forward declarations for printer/parser types.
- Integration role: common umbrella header for C-family language implementation across parser, printer, and varobj modules.
- Risks: this header couples C support with several C++ helpers, so include consumers implicitly depend on mixed-language facilities.
- Study notes: `c_string_type_values` is a bit-pattern design, not just an enum list; `C_CHAR` is OR-ed with string-width classes.

## `sources/binutils-gdb/gdb/c-support.h`
- Purpose: tiny helper header for identifying valid identifier characters in C/C++-style lexing.
- Important symbols:
  - `c_ident_is_alpha`: `isalpha` plus any byte with high bit set.
  - `c_ident_is_alnum`: `isalnum` plus any byte with high bit set.
- Dependencies: relies on `c_isalpha` / `c_isalnum` from surrounding support headers.
- Integration role: shared lexical convenience for parsers or scanners that accept non-ASCII/high-bit bytes in identifiers without doing full Unicode validation.
- Risks: intentionally permissive; accepts all high-bit bytes even when not valid UTF-8 identifier characters.
- Study notes: comments explicitly state the simplification is deliberate to avoid encoding-sensitive parsing complexity.

## `sources/binutils-gdb/gdb/c-typeprint.c`
- Purpose: prints C/C++ types in source-like syntax, including structs/classes/unions/enums, function signatures, cv-qualifiers, nested types, and typedefs.
- Important symbols:
  - `c_print_type` / `c_print_type_1`: main public and recursive entry points.
  - `print_name_maybe_canonical`: canonicalizes names through typedef substitution unless `raw`.
  - `c_type_print_varspec_prefix` / `suffix`: reconstruct declarator syntax around pointers, arrays, methods, member pointers, refs.
  - `c_type_print_modifier`: prints `const`, `volatile`, `restrict`, `_Atomic`, and address-space tags.
  - `cp_type_print_derivation_info`, `cp_type_print_method_args`, `c_type_print_args`: C++-specific signature formatting.
  - `c_type_print_base_struct_union` / `_enum` / `_1`: heavy recursive printers for composite types.
  - `remove_qualifiers`, `is_type_conversion_operator`: string-based helpers for demangled C++ method presentation.
- Dependencies: relies on `type`, `symbol`, demangling, C++ ABI helpers, CLI styles, type-print options, and offset-printing support.
- Integration role: shared type pretty-printer used by `ptype`, value displays, and symbol/type diagnostics.
- Risks:
  - Considerable behavior is string-based: typedef canonicalization, demangled-name surgery, operator detection, qualifier stripping.
  - Output formatting depends on many flags (`raw`, `print_offsets`, `print_methods`, `print_typedefs`, nested type limit); studying bugs requires tracking option state.
  - Struct/union expansion with offsets mutates a local `print_offset_data`; nested offset correctness is subtle.
- Study notes: understanding declarator printing requires reading prefix/suffix recursion together. For C++ class printing, follow the order: bases -> fields -> methods -> nested types -> typedefs.

## `sources/binutils-gdb/gdb/c-valprint.c`
- Purpose: prints C/C++ values with language-aware rules for strings, pointers, arrays, structs, RTTI, vtables, and character-like integers.
- Important symbols:
  - `c_textual_element_type`: heuristic deciding whether a scalar/array/pointer element type should print as text.
  - `print_unpacked_pointer`: pointer printer that can show symbolic addresses, pointee strings, or vtable contents.
  - `c_value_print_array`, `c_value_print_ptr`, `c_value_print_struct`, `c_value_print_int`: per-type helpers.
  - `c_value_print_inner`: dispatch by type code.
  - `c_value_print`: outer wrapper that prints type annotations, dereferences refs, and optionally applies RTTI/object-printing adjustments.
- Dependencies: uses value/type systems, target memory access, C++ ABI/vtable helpers, minimal symbols, and generic value-print infrastructure.
- Integration role: primary language-specific value printer for C-family languages, sitting on top of `common_val_print` / `generic_value_print`.
- Risks:
  - String heuristics are intentionally approximate, using typedef names and one-byte-int rules; they can misclassify data as text or vice versa.
  - RTTI/objectprint path can recast values and pointer addresses before printing; observed type may differ from static type.
  - Vtable printing has separate pointer-vs-struct handling depending on thunk style/debug representation.
- Study notes: when debugging output differences, separate three layers: outer type annotation in `c_value_print`, type-code dispatch in `c_value_print_inner`, then special printers like arrays/pointers.

## `sources/binutils-gdb/gdb/c-varobj.c`
- Purpose: implements MI/varobj child enumeration and naming logic for C and C++ values.
- Important symbols:
  - `adjust_value_for_child_access`: canonicalizes parent access by dereferencing pointers-to-struct/union and optionally casting to actual RTTI type.
  - `c_number_of_children`, `c_describe_child`, `c_value_of_variable`: C varobj child counting, naming, path-expression generation, and display string generation.
  - `varobj_is_anonymous_child`: recognizes synthetic names for anonymous struct/union children.
  - `cplus_number_of_children`, `cplus_describe_child`, `cplus_class_num_children`: C++ extensions adding fake `public`/`private`/`protected` sections and base-class handling.
  - exported ops tables: `c_varobj_ops`, `cplus_varobj_ops`.
- Dependencies: ties together `value`, `type`, RTTI/objectprint settings, `varobj` APIs, and value printing.
- Integration role: determines how frontends see expandable variables, including field trees and expression paths for updating/evaluating children.
- Risks:
  - Path expression generation is heuristic and can intentionally return empty strings for anonymous/unaddressable children.
  - Pointer dereference failures are swallowed into null child values rather than surfaced as exceptions.
  - C++ “fake child” grouping by accessibility depends on field ordering and omits artificial/vptr fields manually.
- Study notes: child metadata is computed in one place (`c_describe_child` / `cplus_describe_child`), then thin wrappers expose name/type/value/path individually.

## `sources/binutils-gdb/gdb/cgen-remap.h`
- Purpose: preprocessor-only name remapping layer for CGEN-generated headers.
- Important symbols/configuration:
  - Requires `GDB_CGEN_REMAP_PREFIX` before inclusion.
  - Macro pipeline: `GDB_CGEN_REMAP_2` -> `_1` -> `GDB_CGEN_REMAP`.
  - Remaps a fixed set of CGEN identifiers (`cgen_operand_type`, `cgen_cpu_desc`, `CGEN_INSN_TABLE`, etc.) to prefixed names.
- Dependencies: pure macro header; no runtime dependencies.
- Integration role: prevents C++ ODR/name collisions when multiple CGEN-generated interfaces are included into GDB.
- Risks: only listed symbols are remapped; newly introduced CGEN names must be added manually or collisions remain.
- Study notes: the header is intentionally mechanical; correctness depends on include ordering and the caller defining the prefix first.

## `sources/binutils-gdb/gdb/char-print.c`
- Purpose: implements `wchar_printer`, a reusable character/string literal printer that converts target bytes to printable escaped host text.
- Important symbols:
  - `wchar_printer::printable`, `printable_and_convertible`: decide when to emit raw chars vs escapes, including hex-escape follow-on hazards.
  - `print_char`, `print_escape`: emit C-like escape syntax.
  - `get_default_encoding`: infers charset from target type width/name/endianness.
  - `print(int c, ui_file*)`: prints a single quoted character literal.
  - `count_next_character`, `print_converted_chars_to_obstack`, `print(stream,string,...)`: convert strings via `wchar_iterator`, collapse repeats, handle incomplete sequences, and append ellipses.
- Dependencies: uses `wchar_iterator`, charset conversion, type packing/extraction, value print options, and wide-character helpers.
- Integration role: provides a lower-level literal-printing primitive that language code can reuse instead of reimplementing escaping/charset logic.
- Risks:
  - Repeat compression and truncation depend on user print options and on conversion results; behavior around invalid/incomplete multibyte sequences is intentionally lossy but user-visible.
  - `printable_and_convertible` assumes UTF-8 host encoding is always convertible and otherwise probes `wcrtomb`; that is pragmatic, not exhaustive.
- Study notes: this file separates “classification” from “emission” cleanly. The second `print` method is the more complex one and is the best starting point.

## `sources/binutils-gdb/gdb/char-print.h`
- Purpose: declares wide-character backed printing helpers for character and string literal display.
- Important symbols:
  - `obstack_wide_file`: `ui_file` adapter that writes `gdb_wchar_t` data into an obstack.
  - `wchar_printer`: configurable printer for quoted characters/strings with overridable `printable`, `print_char`, and `print_escape`.
  - nested `converted_character`: stores per-iteration converted chars, original bytes, result state, and repeat count.
- Dependencies: `gdb_wchar.h`, `gdbtypes.h`, `ui-file.h`, `charset.h`, obstack support.
- Integration role: abstraction layer between target encodings and language-specific syntax printers.
- Risks:
  - The class retains mutable state like `m_need_escape` and buffered wide output; callers should use instances in a single linear print flow.
  - `MAX_WCHARS = 4` assumes `wchar_iterator` conversion granularity never exceeds that bound.
- Study notes: extension points are protected virtuals, so non-C-like languages could subclass this while reusing conversion/repeat logic.

## `sources/binutils-gdb/gdb/charset-list.h`
- Purpose: compile-time fallback/default list of supported charset names, used when runtime discovery is unavailable or insufficient.
- Important symbols/configuration:
  - `DEFAULT_CHARSET_NAMES` macro contains `"auto"` first, followed by a very large iconv-derived charset alias list.
  - Comment documents generation via `iconv -l | sed ...`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: feeds `default_charset_names` in `charset.c`; also defines expected ordering semantics (`"auto"` first).
- Risks:
  - This list is static and alias-heavy; it can drift from the platform’s actual iconv support or include duplicates/legacy names.
  - Because it is a macro, compile-time inclusion size is large and easy to overlook.
- Study notes: it is data, not logic; the key behavior is that `"auto"` must remain the first entry.

## `sources/binutils-gdb/gdb/charset.c`
- Purpose: implements GDB-wide host/target charset management, conversion, charset discovery, and `wchar_iterator`.
- Important symbols/configuration:
  - Global settings and show/set handlers: `host_charset_name`, `target_charset_name`, `target_wide_charset_name`, `show_*`, `validate`.
  - `host_charset`, `target_charset`, `target_wide_charset`: runtime accessors with `"auto"` resolution.
  - `convert_between_encodings`: central iconv wrapper with obstack output and optional transliteration-to-escape behavior on invalid input.
  - `wchar_iterator`: incremental converter from target bytes to internal `gdb_wchar_t`.
  - Charset discovery: `find_charset_names`, with platform-specific branches using `iconvlist`, spawning `iconv -l`, or `PHONY_ICONV`.
  - `INIT_GDB_FILE (charset)`: module initialization registering `set/show charset`, `host-charset`, `target-charset`, `target-wide-charset`.
- Dependencies: CLI command framework, obstack support, environment/process helpers, arch utilities, optional Win32 APIs, and iconv.
- Integration role: foundational conversion service used by expression parsing, string/value printing, and any feature that moves text between host and inferior encodings.
- Risks:
  - Multiple platform/configuration branches (`PHONY_ICONV`, `iconvlist`, external `iconv -l`, Win32) mean behavior varies materially by build environment.
  - `convert_between_encodings` may emit octal escape text instead of converted bytes when `translit_char` is requested; callers must expect mixed semantic output.
  - Runtime charset auto-detection can depend on locale/`nl_langinfo` or codepage quirks; comments already document Solaris/Darwin/Windows edge cases.
- Study notes: the file is split into three big concerns: settings/commands, conversion primitives, and charset enumeration. `wchar_iterator` is especially important because `char-print.c` builds on it.

## `sources/binutils-gdb/gdb/charset.h`
- Purpose: public interface for charset conversion and wide-character iteration.
- Important symbols:
  - accessors: `host_charset`, `target_charset`, `target_wide_charset`.
  - `transliterations` enum and `convert_between_encodings`.
  - `wchar_iterate_result` and `wchar_iterator` class.
  - `host_letter_to_control_character`, `HOST_ESCAPE_CHAR`, `HOST_UTF32`.
- Dependencies: vector support and externally provided `gdbarch`, `gdb_byte`, `iconv_t`, `gdb_wchar_t` types.
- Integration role: shared contract used by printers, parsers, and any module that needs encoding translation.
- Risks:
  - API exposes conversion in terms of raw bytes plus per-character width; callers must supply correct width semantics for variable-width encodings.
  - `wchar_iterator` documents that invalid input advances by constructor `WIDTH`, which is a policy choice callers must understand.
- Study notes: read the comments closely; they define the semantic contract more precisely than the types alone.

## `sources/binutils-gdb/gdb/check-gdbarch.py`
- Purpose: repository maintenance script that scans GDB source for `gdbarch_*` accessor/setter usage and reports components that are never set or never called.
- Important symbols/configuration:
  - Imports `gdbarch_components` for side effects that populate `gdbarch_types.components`.
  - Builds `defined_names`, `set_names`, `called_names` from component metadata plus lexer token scans.
  - `find_local_files` and `glob.glob("*/*.[ch]")` define scan scope.
  - Regex `^(set_)?gdbarch_([a-zA-Z0-9_]+)$` classifies identifiers.
- Dependencies: Python `glob/re/sys`, `tqdm`, `pygments`, and local `gdbarch_*` Python modules.
- Integration role: static-analysis helper for architecture hook hygiene, likely used manually by maintainers from the `gdb` source dir.
- Risks:
  - Token-based scanning over all names is heuristic; it may miss generated/indirect uses or misclassify names that merely match the regex.
  - Assumes current working directory is `gdb` srcdir and exits otherwise.
- Study notes: `predicate` components are treated as both defined and set via synthesized `<name>_p`, which matters when interpreting reports.

## `sources/binutils-gdb/gdb/check-include-guards.py`
- Purpose: pre-commit/manual script that validates and optionally rewrites header include guards to match repository-relative file names.
- Important symbols/configuration:
  - `DEF`, `OLDDEF`: recognize modern `#ifndef` and older `#if !defined(...)` styles.
  - `EXCLUDED`: glob patterns skipped from checking.
  - `skip_comments_and_blanks`: skips leading block comments and blank lines before the guard.
  - `check_header`: computes expected symbol by uppercasing path and mapping `-`, `.`, `/` to `_`; validates first guard, matching `#define`, and final `#endif`.
  - `--update`: enables in-place rewrites instead of failing.
- Dependencies: Python stdlib only (`fnmatch`, `re`, `sys`, typing).
- Integration role: enforces a consistent header-guard convention across the source tree.
- Risks:
  - Assumes headers start with `/* ... */`; other comment styles or unusual prologues fail.
  - Exits on first failure, so bulk cleanup feedback is one-file-at-a-time unless using `--update`.
  - Only checks the outer guard shape, not duplicate/inner guard misuse.
- Study notes: expected guard names are purely path-derived, so repository moves/renames imply guard updates.
