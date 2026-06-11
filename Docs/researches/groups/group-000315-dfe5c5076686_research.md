## `sources/binutils-gdb/gdb/guile/scm-ports.c`
- Purpose: bridges Guile ports to GDB I/O and target memory. It exposes read-only accessors for GDB stdio ports, temporary output/error redirection helpers, and `open-memory` ports backed by inferior memory.
- Important symbols: `ioscm_file_port` adapts a Scheme port to GDB `ui_file`; `ioscm_memory_port` tracks `[start,end)`, `size`, and current offset; `stdio_port_desc`/`memory_port_desc` define Guile port types; `gdbscm_initialize_ports` installs exported procedures and keywords `#:mode`, `#:start`, `#:size`.
- Dependencies/integration: uses Guile port APIs (`scm_make_port_type`, `scm_set_port_*`), GDB UI streams (`gdb_stdout`, `gdb_stderr`, `redirectable_*`, `ui_out_redirect_pop`), and target memory APIs (`target_read_memory`, `target_write_memory`). The pretty-printer and general Scheme runtime can reuse these ports for debugger I/O and raw memory access.
- Risks: `open-memory` defaults the end bound to `~(CORE_ADDR) 0`, so the max address is intentionally excluded; seek/write semantics are strict and raise Scheme errors on overflow or out-of-range access; stdout redirection logic is subtle because the helper updates `current_uiout` and `redirectable_stderr`, so behavior depends on GDB’s UI redirection conventions.
- Study notes: `ioscm_parse_mode_bits` allows only `r`, `w`, optional `+`, `0`, `b`; empty memory ranges are forced unbuffered; stdio reads are only honored for `input_port_scm`, and writes escape only NUL bytes as `"\\000"`.

## `sources/binutils-gdb/gdb/guile/scm-pretty-print.c`
- Purpose: implements Guile-side pretty-printer registration and execution for GDB values, including printer lookup, string rendering, child iteration, and display-hint-based formatting.
- Important symbols: `<gdb:pretty-printer>` smob stores `name`, `enabled`, `lookup`; `<gdb:pretty-printer-worker>` stores `display_hint`, `to_string`, `children`; `ppscm_find_pretty_printer` searches objfile, then progspace, then global printer lists; `gdbscm_apply_val_pretty_printer` is the extension hook GDB calls while printing values.
- Dependencies/integration: consumes objfile/progspace printer lists via `ofscm_objfile_smob_pretty_printers` and `psscm_pspace_smob_pretty_printers`; converts between Scheme and core GDB values via `vlscm_*`; uses iterator and lazy-string helpers for child traversal and string display.
- Risks: arbitrary Scheme code runs during printing, so this file does heavy type validation and exception wrapping; malformed printer lists or wrong return types become printed `<gdb:exception>` diagnostics instead of hard failures; map formatting assumes children arrive in alternating key/value order.
- Study notes: `to_string` may return `#f`, string, lazy string, or `<gdb:value>`; bad display hints are non-fatal and downgraded to `HINT_NONE`; memory errors get special user-facing formatting (`<error reading variable...>`) instead of full stack-style exception output.

## `sources/binutils-gdb/gdb/guile/scm-progspace.c`
- Purpose: wraps GDB `program_space` objects as `<gdb:progspace>` smobs and exposes progspace queries plus progspace-local pretty-printer lists.
- Important symbols: `pspace_smob` stores raw `program_space*`, `pretty_printers`, and `containing_scm`; `psscm_pspace_data_key` caches one smob per progspace; `psscm_deleter` invalidates the smob and unprotects it when the progspace is deleted.
- Dependencies/integration: depends on GDB’s `program_spaces` registry, objfile iteration, and pretty-printer layering; `current-progspace` and `progspaces` provide Scheme-visible entry points that pretty-printer lookup uses indirectly.
- Risks: validity is explicit, not implicit; callers must use `progspace-valid?` or validated access paths after deletion. Pretty-printer list access does not require validity, so stale progspace objects can still carry Scheme-side printer lists even after the core progspace pointer is cleared.
- Study notes: `progspace-objfiles` excludes separate debug objfiles by checking `separate_debug_objfile_backlink == NULL`; object identity is stable through the registry cache and GC protection.

## `sources/binutils-gdb/gdb/guile/scm-safe-call.c`
- Purpose: centralizes “safe” entry into Guile from GDB, catching exceptions, optionally printing stacks immediately or returning wrapped `<gdb:exception>` objects for deferred handling.
- Important symbols: `gdbscm_with_guile` is the high-level wrapper for command-style execution; `gdbscm_call_guile` returns Scheme results or exception smobs; `gdbscm_safe_call_{0..4}` and `gdbscm_safe_apply_1` are arity-specific helpers; `gdbscm_safe_eval_string`, `gdbscm_safe_source_script`, and `gdbscm_enter_repl` are user-facing utilities.
- Dependencies/integration: built on Guile `scm_with_guile`, `scm_c_catch`, stack capture APIs, and GDB’s exception printing/wrapping helpers. Other Guile bridge files rely on these wrappers to call Scheme callbacks without crashing GDB.
- Risks: comments emphasize continuation barriers, but the current build path uses `scm_with_guile` and leaves `scm_c_with_continuation_barrier` disabled under `#if 0`; if continuation capture matters, this file is where that contract would need revalidation.
- Study notes: “printing” and “recording” exception flows are separate; `ok_excps`/`excp_matcher` let some exception classes bypass the extra `gdb:with-stack` wrapping; relative script paths are normalized to absolute paths before `scm_c_primitive_load_path`.

## `sources/binutils-gdb/gdb/guile/scm-string.c`
- Purpose: provides string/charset conversion helpers between Guile and GDB, plus a Scheme-visible `string->argv` utility using GDB’s argument parsing rules.
- Important symbols: `gdbscm_scm_to_string` / `gdbscm_scm_from_string` are no-throw charset-aware converters; `gdbscm_scm_to_host_string` / `gdbscm_scm_from_host_string` specialize to `host_charset()`; `gdbscm_string_to_argv` exposes command-line splitting behavior.
- Dependencies/integration: uses Guile string conversion APIs, GDB charset helpers, and `gdb_argv` from `buildargv.h`. Many other bridge files use the conversion helpers to avoid raw Guile exceptions during encoding work.
- Risks: `gdbscm_scm_string_to_int` uses `atoi` despite the comment requiring a valid integer string, so validation is entirely the caller’s responsibility; non-NUL-terminated outputs from `scm_to_stringn` are an API limitation explicitly preserved here.
- Study notes: “latin1” paths are chosen when the code wants Guile conversions that do not themselves raise exceptions; strict conversion returns a `<gdb:exception>` instead of throwing; `string->argv` returns `SCM_EOL` for empty input.

## `sources/binutils-gdb/gdb/guile/scm-symbol.c`
- Purpose: exposes GDB `symbol` objects to Scheme, supports symbol lookup/value extraction, and keeps symbol smobs `eq?`-stable while their backing objfile or architecture lives.
- Important symbols: `symbol_smob` wraps `struct symbol*`; objfile-owned symbols are tracked via `syscm_objfile_data_key`, arch-owned symbols via `syscm_gdbarch_data_key`; `lookup-symbol`, `lookup-global-symbol`, and `symbol-value` are the main operational APIs.
- Dependencies/integration: relies on block/frame/symtab/value bridges, `lookup_symbol`/`lookup_global_symbol`, and `read_var_value`. It also exports Python-compatible integer constants for location classes and search domains.
- Risks: invalidation on objfile deletion is explicit, so any later access must pass through `syscm_get_valid_symbol_smob_arg_unsafe`; `symbol-value` documents a real limitation: it cannot recover the original block used for lookup, so nested-function cases can produce incorrect values.
- Study notes: `lookup-symbol` defaults to the selected frame’s block when `#:block` is omitted; typedef symbols are rejected by `symbol-value`; `symbol-variable?` is based on `loc_class` filtering, not a richer semantic classification.

## `sources/binutils-gdb/gdb/guile/scm-symtab.c`
- Purpose: wraps source-level symbol tables (`<gdb:symtab>`) and symtab-and-line records (`<gdb:sal>`), with objfile lifetime tracking and source-location lookup.
- Important symbols: `symtab_smob` is eqable and invalidated when the objfile dies; `sal_smob` stores its own copy of `symtab_and_line` plus a backlink `symtab_scm`; `find-pc-line` maps an address to a Scheme SAL object.
- Dependencies/integration: depends on objfile-backed symtabs, blockvectors for global/static block access, and source lookup via `find_sal_for_pc`. Other files use these wrappers when symbols or values need source metadata.
- Risks: SAL validity is indirect and depends on the referenced symtab object; a SAL with no symtab is still considered valid. The SAL printer appears to label itself with `symtab_smob_name` instead of `sal_smob_name`, which is at least a diagnostic inconsistency.
- Study notes: `symtab-objfile`, `symtab-global-block`, and `symtab-static-block` are thin wrappers around compunit data; `sal-last` reports `end - 1`, making the API inclusive even though the stored GDB range end is exclusive.

## `sources/binutils-gdb/gdb/guile/scm-type.c`
- Purpose: exposes GDB types and fields to Scheme, including lookup, qualification changes, derived pointer/reference/array/vector types, composite field access, and type equality.
- Important symbols: `type_smob` is eqable and either objfile-backed or globally uniqued; `field_smob` carries a containing type SCM plus field index; `tyscm_deleter` preserves objfile-owned types by deep-copying them before objfile teardown; `%type-next-field!` drives field iterators.
- Dependencies/integration: integrates with GDB type constructors (`lookup_pointer_type`, `lookup_array_range_type`, `make_cv_type`, `copy_type_recursive`), language/type printers, and the generic iterator framework.
- Risks: this file preserves type usability after objfile deletion by copying types, so type smobs do not follow the simpler “invalidate on free” model used by symbols/symtabs. A visible mismatch exists in `field-bitsize`: it returns `field->loc_bitpos()` rather than an obvious bitsize accessor, which is worth verifying against GDB’s field model.
- Study notes: `tyscm_get_composite` strips typedefs and pointer/reference layers before requiring struct/union/enum; `type-field` and `type-has-field?` only search direct fields, not inherited/base fields; `type-range` falls back to zeroes for non-constant bounds.

## `sources/binutils-gdb/gdb/guile/scm-utils.c`
- Purpose: hosts shared Guile bridge utilities: module exports, debug printing, custom argument parsing, integer conversions, GC-friendly string/argv duplication, and Guile version checks.
- Important symbols: `gdbscm_define_variables/functions/integer_constants` populate the `gdb` module; `gdbscm_parse_function_args` implements the mini format language used across the binding layer; `gdbscm_gc_xstrdup` and `gdbscm_gc_dup_argv` allocate Scheme-GC-managed C data.
- Dependencies/integration: almost every Guile bridge file uses this file for function registration and argument parsing. The format language supports required, optional, keyword, and rest args using `s t i u l n L U O | # .`.
- Risks: invalid format strings and some parser invariants are enforced with `gdb_assert`, so authoring mistakes are debug-fatal rather than recoverable; `'s'` extraction allocates C strings that must be freed or dynwinded correctly, which is why the parser tracks `allocated_strings`.
- Study notes: `extract_arg` is strict about booleans (`#f`/non-`#f` is not enough); keyword parsing consumes leading keyword/value pairs from the rest list and can leave remaining rest args intact; integer conversions standardize on 64-bit Scheme APIs.

## `sources/binutils-gdb/gdb/guile/scm-value.c`
- Purpose: exposes GDB runtime values to Scheme, including construction, lazy values, casts, dereference/reference helpers, field/subscript access, inferior calls, string/bytevector/number conversions, printing, expression parsing, and history integration.
- Important symbols: `value_smob` caches `address`, `type`, and `dynamic_type` and links every live Scheme value into `values_in_scheme`; `gdbscm_preserve_values` preserves type ownership across objfile deletion; exported procedures include `make-value`, `make-lazy-value`, `value-*` accessors/converters, `parse-and-eval`, and history helpers.
- Dependencies/integration: deeply tied to core GDB value machinery (`value_ind`, `value_cast`, `call_function_by_hand`, `parse_and_eval`, `c_get_string`, RTTI helpers) and to the type/lazy-string bridges. Pretty-printing and other Scheme APIs consume these value smobs heavily.
- Risks: API/documentation mismatches are visible here. `value-address` is documented as returning an integer but caches the result of `value_addr(value)` wrapped as another `<gdb:value>`. `value->string` docs mention string error modes, but the implementation accepts Scheme symbols like `'error` and `'substitute`. Numeric conversion to real rejects lossy conversions by round-tripping through a `double`.
- Study notes: lazy values are explicit (`value-lazy?`, `value-fetch-lazy!`); `value-dynamic-type` only attempts RTTI for struct values and pointers/references to struct; `value->lazy-string` infers length from arrays when possible and otherwise uses `-1` as “read until terminator.”
