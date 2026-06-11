## `sources/binutils-gdb/gdb/guile/scm-breakpoint.c`
- Purpose: exposes GDB breakpoints to Guile via `<gdb:breakpoint>` smobs, with a two-phase lifecycle: `make-breakpoint` records an inert spec, `register-breakpoint!` creates the real GDB breakpoint.
- Important symbols: `breakpoint_smob` stores pending spec, GDB `breakpoint *`, breakpoint number, GC backlink, and Scheme `stop` predicate; `pending_breakpoint_scm` bridges constructor/observer timing; `breakpoint_integer_constants` exports `BP_*` and `WP_*`.
- Dependencies/integration: heavily coupled to GDB breakpoint internals (`create_breakpoint`, watchpoint wrappers, observers, `set_breakpoint_condition`, `breakpoint_set_*`); integrates Scheme stop conditions through `gdbscm_breakpoint_has_cond` and `gdbscm_breakpoint_cond_says_stop`.
- Risks/study notes: object validity is pointer-based and deletion-driven, so many APIs first gate on `bp != NULL`; `pending_breakpoint_scm` is global state and assumes synchronous creation/observer ordering; `bpscm_breakpoint_deleted` re-looks up by number instead of using `b` directly, which is called out by its own TODO.

## `sources/binutils-gdb/gdb/guile/scm-cmd.c`
- Purpose: implements Scheme-defined CLI commands as `<gdb:command>` smobs, again with make/register separation to avoid constructor side effects.
- Important symbols: `command_smob` holds canonicalized command name, prefix metadata, doc, `invoke` and `complete` procedures, subcommand list for prefixes, and `cmd_list_element *`; `cmdscm_completers[]` maps exported `COMPLETE_*` constants to native completer functions.
- Dependencies/integration: uses CLI registration APIs (`add_cmd`, `add_prefix_cmd`, `add_basic_prefix_cmd`, `add_show_prefix_cmd`), command parsing via `lookup_cmd_1`, and Guile safe-call wrappers for invocation/completion.
- Risks/study notes: completion handling is permissive but fragile around user return types; iterator completion loop appears suspicious because it breaks on successful `cmdscm_add_completion` instead of continuing, so the iterator path deserves close review; GC protection relies on command destroyer callbacks to release context-backed smobs.

## `sources/binutils-gdb/gdb/guile/scm-color.c`
- Purpose: wraps `ui_file_style::color` as `<gdb:color>` and exposes construction/query helpers for CLI color parameters and styling output.
- Important symbols: `color_smob`, `colorspaces[]`, `make-color`, and queries like `color-string`, `color-colorspace`, `color-index`, `color-components`, `color-escape-sequence`.
- Dependencies/integration: built on `ui_file_style::color`, `color_space`, `parse_var_color`, and terminal styling checks via `term_cli_styling()`.
- Risks/study notes: constructor accepts multiple encodings of color state (integer, string, RGB list, undefined), so argument validation is a main concern; list-valued construction is explicitly restricted to `COLORSPACE_RGB_24BIT`; useful as the value carrier for parameter type `PARAM_COLOR` in `scm-param.c`.

## `sources/binutils-gdb/gdb/guile/scm-disasm.c`
- Purpose: provides `arch-disassemble`, returning a Scheme list of instruction alists from either target memory or a caller-supplied seekable port.
- Important symbols: `gdbscm_disassembler` subclasses `gdb_disassembler` and carries Scheme port plus address offset; instruction records are built by `dascm_make_insn` with `address`, `asm`, and `length` keys.
- Dependencies/integration: uses `gdbarch`, `gdb_print_insn`, `gdb_disassembler`, and a Guile-mediated `read_memory_func` so disassemblers can consume bytes from Scheme I/O.
- Risks/study notes: port-backed disassembly assumes seeking and exact reads; `start + size` overflow is explicitly rejected; loop termination depends on instruction lengths returned by the disassembler, so malformed/zero-length results would be important to audit in surrounding GDB code.

## `sources/binutils-gdb/gdb/guile/scm-exception.c`
- Purpose: central exception bridge between Guile and GDB, modeling Scheme-side failures as `<gdb:exception>` smobs and converting native `gdb_exception` values into Scheme errors.
- Important symbols: `exception_smob`, exported constructors/accessors (`make-exception`, `exception-key`, `exception-args`), special keys like `gdb:error`, `gdb:memory-error`, `gdb:user-error`, `gdb:invalid-object-error`, and `gdb:with-stack`.
- Dependencies/integration: relies on Guile `throw` semantics, lazy lookup of Scheme printers `%print-exception-message` and `%print-exception-with-stack`, and current `gdbscm_print_excp` style for stack printing behavior.
- Risks/study notes: this file defines the error vocabulary used across the Guile bridge, so callers depend on its key conventions; printing paths intentionally avoid recursive exception machinery when printers themselves fail; exception-count tracking is only for diagnostics/perf monitoring.

## `sources/binutils-gdb/gdb/guile/scm-frame.c`
- Purpose: exposes stack frames as eq?-able `<gdb:frame>` smobs, keyed per inferior so repeated wrapping returns the same Scheme object when possible.
- Important symbols: `frame_smob` stores `frame_id`, `gdbarch`, owning `inferior`, and the `frame_id_is_next` hack for corrupt-stack tail frames; registry key `frscm_inferior_data_key` holds per-inferior frame maps.
- Dependencies/integration: wraps frame APIs such as `frame_find_by_id`, `get_prev_frame`, `get_frame_block`, `find_frame_funname`, `read_var_value`, `select_frame`, and uses other Guile wrappers for blocks, symbols, SALs, values, and architectures.
- Risks/study notes: validity depends both on inferior lifetime and current inferior identity, so changing inferiors invalidates access even if the frame id still exists elsewhere; corrupt-stack handling is subtle and worth tracing before modifying equality/lookup behavior; many methods first map smob back to `frame_info_ptr`, which may fail after execution advances.

## `sources/binutils-gdb/gdb/guile/scm-gsmob.c`
- Purpose: shared infrastructure for all GDB Guile smobs, including type registration, generic kind introspection, and helpers for eq?-able smob pointer maps.
- Important symbols: `gdbscm_make_smob_type` wraps Guile smob registration and exports the smob class into the current module; `gdbscm_init_gsmob`, `gdbscm_init_chained_gsmob`, and `gdbscm_init_eqable_gsmob` initialize common bases.
- Dependencies/integration: uses Guile smob APIs plus GDB `hashtab` helpers; other files depend on `gdbscm_create_eqable_gsmob_ptr_map`, `gdbscm_find_eqable_gsmob_ptr_slot`, and `gdbscm_clear_eqable_gsmob_ptr_slot`.
- Risks/study notes: registered smob detection keys off Guile type codes, so correctness of `registered_gsmobs` underpins type assertions across the bridge; eq?-able maps are manual and require each user to clear entries on object invalidation/free.

## `sources/binutils-gdb/gdb/guile/scm-iterator.c`
- Purpose: defines a minimal generic `<gdb:iterator>` smob used to stream collections to Scheme without materializing full lists.
- Important symbols: `iterator_smob` contains iterated object, mutable progress token, and `next!` procedure; exported helpers include `make-iterator`, `iterator-object`, `iterator-progress`, `set-iterator-progress!`, `iterator-next!`, and an `end-of-iteration` marker.
- Dependencies/integration: mostly self-contained atop Guile safe-call wrappers; other bridge code, notably command completion, can accept iterators as a result form.
- Risks/study notes: end-of-iteration is convention-based rather than enforced by type, so iterator producers/consumers must agree on markers; safety primarily comes from `gdbscm_safe_call_1`, not from richer iterator protocol checks.

## `sources/binutils-gdb/gdb/guile/scm-lazy-string.c`
- Purpose: wraps deferred string values as `<gdb:lazy-string>`, capturing address, length, encoding, and type without immediately fetching inferior memory.
- Important symbols: `lazy_string_smob`, constructors `lsscm_make_lazy_string[_smob]`, conversion helper `lsscm_safe_lazy_string_to_value`, and printing helper `lsscm_val_print_lazy_string`.
- Dependencies/integration: ties into type wrappers, `value_at_lazy`, `value_from_pointer`, `lookup_array_range_type`, and `val_print_string`; used by value conversion in `scm-math.c` and likely elsewhere in the Guile value layer.
- Risks/study notes: constructor enforces invariants (`length >= -1`, no nonzero length at address 0, non-null type); `lazy-string-encoding` appears buggy because it checks `ls_smob != NULL` rather than `ls_smob->encoding != NULL`, which could pass a null C string into conversion; pointer types with explicit length are converted to synthetic arrays, including a special zero-length workaround.

## `sources/binutils-gdb/gdb/guile/scm-math.c`
- Purpose: provides arithmetic, bitwise, comparison, and Scheme-to-`<gdb:value>` conversion helpers so Guile code can operate in target type semantics rather than host semantics.
- Important symbols: unary/binary opcode enums, `vlscm_unop[_gdbthrow]`, `vlscm_binop[_gdbthrow]`, rich comparisons `value=?`/`value<?`/etc., and conversion core `vlscm_convert_typed_value_from_scheme`.
- Dependencies/integration: built on GDB `value_*` operations, current architecture/language, builtin target types, string conversion via target charset, and lazy-string conversion from `scm-lazy-string.c`.
- Risks/study notes: pointer arithmetic gets special handling for add/sub, including pointer difference returning builtin target `long`; numeric conversion is target-width aware but still bounded by what Guile integer predicates can represent on the host side; this file is the main coercion boundary for many higher-level APIs, so conversion errors here propagate widely.

## `sources/binutils-gdb/gdb/guile/scm-objfile.c`
- Purpose: wraps objfiles as `<gdb:objfile>` smobs, caches one wrapper per objfile, and exposes per-objfile pretty-printer lists plus the transient “current objfile” during script loading.
- Important symbols: `objfile_smob`, registry key `ofscm_objfile_data_key`, accessors for filename/progspace/pretty-printers, and script hooks `gdbscm_source_objfile_script` / `gdbscm_execute_objfile_script`.
- Dependencies/integration: integrates with objfile registries, program spaces, and extension-language objfile script loading; pretty-printer storage is purely Scheme-side state hung off the smob.
- Risks/study notes: validity is registry-driven and deletion clears `objfile` plus unprotects the SCM; `ofscm_current_objfile` is ambient global state only valid during script source/eval calls, so callers must not retain assumptions outside those windows.

## `sources/binutils-gdb/gdb/guile/scm-param.c`
- Purpose: implements Scheme-defined `set/show` parameters as `<gdb:parameter>` smobs, mapping Guile-facing parameter types onto native GDB `var_types`.
- Important symbols: `param_smob`, `pascm_variable` union, `scm_param_types` plus `param_to_var[]`, `make_setting`, `compute_enum_list`, `add_setshow_generic`, `make-parameter`, `register-parameter!`, `parameter-value`, and `set-parameter-value!`.
- Dependencies/integration: deeply tied to GDB CLI parameter machinery (`add_setshow_*` families, `setting`, `literal_def`, `lookup_cmd_composition`) and to `scm-color.c` for `PARAM_COLOR`.
- Risks/study notes: parameter values live inside the smob and are directly bound into GDB command registration callbacks, so lifetime/GC protection is essential after registration; integer parameter handling supports special literals like `#:unlimited`/`#:auto` depending on type and must preserve exact range semantics; `set-func` and `show-func` run after conversion and can surface either user-facing or internal exceptions, with different reporting paths.
