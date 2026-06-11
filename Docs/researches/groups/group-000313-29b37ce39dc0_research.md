## `sources/binutils-gdb/gdb/gnu-v3-abi.c`
- Purpose: implements GDB’s C++ ABI adapter for the GNU G++ v3 ABI and registers it via `cp_abi_ops`. It covers vtable layout synthesis, RTTI discovery, virtual dispatch, pointer-to-member decoding, vtable printing, trampoline skipping, and ABI-driven pass-by-reference inference.
- Important symbols: `gnu_v3_abi_ops`; per-arch caches `vtable_type_gdbarch_data` and `std_type_info_gdbarch_data`; synthesized vtable helpers `get_gdb_vtable_type`, `vtable_ptrdiff_type`, `vtable_address_point_offset`; object inspection paths `gnuv3_dynamic_class`, `gnuv3_get_vtable`, `gnuv3_rtti_type`, `gnuv3_get_typeid`; method-pointer logic `gnuv3_decode_method_ptr`, `gnuv3_print_method_ptr`, `gnuv3_method_ptr_to_value`; printing helpers `compute_vtable_size`, `gnuv3_print_vtable`; ABI return/call semantics in `gnuv3_pass_by_reference`.
- Dependencies: deep coupling to GDB type/value machinery (`type`, `value`, `builtin_type`, `lookup_*`, `value_*`), symbol lookup (`lookup_minimal_symbol*`, `cp_lookup_rtti_type`), DWARF property evaluation (`dwarf2_evaluate_property`), demangling, architecture hooks (`gdbarch_*`), and C++ metadata macros (`TYPE_FN_FIELD_*`, `TYPE_CPLUS_*`).
- Integration role: this is the concrete implementation behind C++-aware debugging behaviors for GNU v3 mangling/ABI. `INIT_GDB_FILE (gnu_v3_abi)` registers it and sets it as the auto default ABI.
- Risks: several operations intentionally guess or reconstruct ABI details from partial data, e.g. synthetic `ptrdiff_t`, no alignment modeling in synthesized vtable structs, RTTI/typeinfo lookup via minimal-symbol demangled names, and constructor triviality inference from incomplete DWARF producer support. Virtual base offset handling hard-fails on “old compiler” layouts or misalignment.
- Study notes: the file is organized around ABI services exposed through `cp_abi_ops`. The most important execution paths are `gnuv3_get_vtable` for object layout access, `gnuv3_decode_method_ptr` for member-function pointers, and `gnuv3_pass_by_reference` for ABI classification of class arguments/results.

## `sources/binutils-gdb/gdb/go-lang.c`
- Purpose: provides core Go language support in GDB: symbol naming/demangling, package extraction, Go builtin type registration, and basic Go type classification.
- Important symbols: `go_main_name` identifies Go entrypoint by minimal symbol; `gccgo_string_p`, `sixg_string_p`, `go_classify_struct_type` detect printable Go strings; `unpack_mangled_go_symbol` parses gccgo mangled names including the newer `"go_0"` v3 form; `go_language::demangle_symbol`, `go_symbol_package_name`, `go_block_package_name` expose package-aware symbol handling; `build_go_types` and `builtin_go_type` cache per-arch Go primitive types.
- Dependencies: relies on `language_defn`, `symbol`/`block` traversal, `lookup_minimal_symbol`, GDB `registry<gdbarch>`, and C/GDB type builders like `init_integer_type`, `init_float_type`, `init_complex_type`.
- Integration role: supplies the backend used by the `go_language` class declared in `go-lang.h`, especially for mangled-name sniffing and builtin type population used by printing/parsing code elsewhere.
- Risks: mangling support is explicitly incomplete and gccgo-centric; comments note unsupported `6g` mangling and ambiguity with already-demangled or foreign-language symbols. Package parsing is heuristic and deliberately rejects many forms to avoid false positives.
- Study notes: the most reusable logic is `unpack_mangled_go_symbol`, which centralizes symbol interpretation. String classification is structural rather than name-based for gccgo, which matters when debug info omits stable typedef names.

## `sources/binutils-gdb/gdb/go-lang.h`
- Purpose: declares the Go language integration surface for GDB and the per-architecture builtin Go type bundle.
- Important symbols: `struct builtin_go_type` enumerates all primitive Go types cached per architecture; `enum go_type` currently distinguishes only `GO_TYPE_STRING`; exported helpers `go_main_name`, `go_classify_struct_type`, `go_symbol_package_name`, `go_block_package_name`, `builtin_go_type`; class `go_language` overrides `language_defn` hooks for demangling, type printing, value printing, parsing, string-type detection, and symbol-name storage policy.
- Dependencies: includes `language.h`, `gdbtypes.h`, `symtab.h`, and `value.h`; the class depends on other translation units to define `print_type`, `value_print_inner`, and `parser`.
- Integration role: this is the public contract between generic GDB language infrastructure and the Go-specific implementation spread across `go-lang.c`, `go-typeprint.c`, and `go-valprint.c`.
- Risks: interface exposes only a narrow `go_type` taxonomy, so higher-level Go semantics are limited unless extended elsewhere. `parser` is declared but not visible here, so this subset does not show expression parsing behavior.
- Study notes: `store_sym_names_in_linkage_form_p()` returning `true` is an important design choice; it means GDB keeps Go linkage names and demangles on demand rather than normalizing symbols up front.

## `sources/binutils-gdb/gdb/go-typeprint.c`
- Purpose: implements Go-specific type pretty-printing.
- Important symbols: `go_language::print_type` special-cases char arrays as `"string"` and otherwise delegates to `c_print_type`.
- Dependencies: depends on `go_language`, GDB type inspection, and C language type printer infrastructure.
- Integration role: this is the Go override for `language_defn::print_type`, giving minimally idiomatic type output without reimplementing the full printer stack.
- Risks: nearly everything falls back to C printing, so composite Go types may print with C-like syntax until more Go-native formatting is added.
- Study notes: the one real semantic override is the array-of-char to `string` mapping, which complements the value printer’s Go-string handling.

## `sources/binutils-gdb/gdb/go-valprint.c`
- Purpose: implements Go-specific value printing, currently focused on strings.
- Important symbols: `print_go_string` reads the string data pointer and length from the first two struct fields, optionally prints address info, validates negative lengths, and calls `val_print_string`; `go_language::value_print_inner` dispatches on `GO_TYPE_STRING` unless raw printing is requested, then falls back to `c_value_print_inner`.
- Dependencies: uses `go_classify_struct_type`, low-level value field extraction via `unpack_value_field_as_long`, style-aware printing, and generic string printing.
- Integration role: provides the Go override for `language_defn::value_print_inner`, making Go strings readable even without Python pretty-printers.
- Risks: implementation assumes the structural field layout detected by `go_classify_struct_type`; malformed debug info or layout mismatches will surface as read errors. Support is intentionally partial: comments say 6g and non-string gccgo objects are handled elsewhere or not here.
- Study notes: the printer does not dereference through abstract language semantics; it directly interprets the concrete debug-layout struct, which explains the tight coupling with `go-lang.c`’s string detection.

## `sources/binutils-gdb/gdb/go32-nat.c`
- Purpose: native target support for DJGPP/go32 on 32-bit x86 DOS environments, where GDB and the inferior share one process and execution is swapped via custom loader/debug runtime support.
- Important symbols: target class `go32_nat_target`; lifecycle methods `create_inferior`, `resume`, `wait`, `mourn_inferior`, register transfer methods `fetch_registers`/`store_registers`, memory transfer `xfer_partial`, terminal redirection methods, and DOS-specific info commands installed in `INIT_GDB_FILE (go32_nat)`. Supporting state includes `regno_mapping`, signal maps, debug-register glue, `child_cmd`, `child_cwd`, and page/descriptor inspection helpers (`go32_sysinfo`, `go32_sldt`, `go32_sgdt`, `go32_sidt`, `go32_pde`, `go32_pte`, `go32_pte_for_address`).
- Dependencies: depends on large parts of native GDB (`inf_child_target`, regcache, breakpoint/watchpoint logic, inferior/thread management) and DJGPP/DPMI APIs (`v2loadimage`, `edi_init`, `run_child`, `__dpmi_*`, `_farpeek*`, descriptor/page-table access, redirection helpers).
- Integration role: plugs a full native backend into GDB for DOS/DJGPP, including process creation, execution control, memory/register access, watchpoints, terminal handling, and user-visible diagnostics.
- Risks: highly platform-specific and stateful. Shared-process debugging means cwd, stdio redirection, exception handlers, and FPU state must be swapped correctly. There are compatibility branches for old DJGPP versions, inline assembly paths, fake PID semantics (`SOME_PID 42`), and manual single-step emulation around `INT` instructions, all of which are fragile.
- Study notes: the file’s long header comment is essential context; without it many design choices look unusual. The core model is “load inferior into debugger process and context-switch manually,” not normal multi-process ptrace-style debugging.

## `sources/binutils-gdb/gdb/gregset.h`
- Purpose: declares the generic interface for moving native `gregset`/`fpregset` register blobs into and out of GDB’s `regcache`.
- Important symbols: compatibility typedefs `gdb_gregset_t`, `gdb_fpregset_t`; APIs `supply_gregset`, `supply_fpregset`, `fill_gregset`, `fill_fpregset`.
- Dependencies: optionally includes `<sys/procfs.h>` and assumes system-provided `gregset_t` / `fpregset_t` unless overridden by `GDB_GREGSET_T` / `GDB_FPREGSET_T`.
- Integration role: this header is a portability seam between native OS register set formats and GDB’s internal register cache abstraction.
- Risks: type aliases are compile-time platform hooks; mismatched overrides could silently skew ABI assumptions for register transfer code.
- Study notes: there is no implementation here; the value is in the contract and the portability macros.

## `sources/binutils-gdb/gdb/gstack-1.in`
- Purpose: shell wrapper that attaches GDB to a live process and prints a cleaned stack backtrace, similar in spirit to `gcore` but without producing a core file.
- Important symbols/configuration: environment overrides `GDB`, `GDBARGS`, `AWK`, `PKGVERSION`, `VERSION`; option parsing for `--help` and `--version`; embedded `awk_script` that waits for an `"ATTACHED"` sentinel, then preserves only `Thread` lines and backtrace frames beginning with `#`.
- Dependencies: requires a usable `awk` implementation and a working `gdb` executable. The here-document sends a small command program to GDB: disable pagination/debuginfod, define `attach-bt`, attach, echo sentinel, `thread apply all bt`.
- Integration role: installed as a user-facing utility script around GDB, likely from build-time substitution because `.in` contains `@PKGVERSION@` and `@VERSION@`.
- Risks: output filtering depends on exact GDB textual conventions (`ATTACHED`, `Thread`, `^#`). If attach fails or output format changes, awk exits with status 2. The script does not validate PID syntax beyond argument count.
- Study notes: the sentinel approach is important; it prevents pre-attach noise from being mistaken for backtrace output.

## `sources/binutils-gdb/gdb/guile/guile-internal.h`
- Purpose: central internal header for GDB’s Guile integration, defining internal helper types, wrapper conventions, exception-translation support, smob infrastructure, and cross-module function declarations.
- Important symbols: `scheme_variable`, `scheme_function`, `scheme_integer_constant`; `as_a_scm_t_subr` overloads to safely cast valid Guile subr signatures; boolean wrapper macros `gdbscm_is_bool/false/true`; smob base structs `gdb_smob`, `chained_gdb_smob`, `eqable_gdb_smob`; exception bridge type `gdbscm_gdb_exception`, `unpack`, `GDBSCM_HANDLE_GDB_EXCEPTION`, and template `gdbscm_wrap`.
- Dependencies: pulls in Guile C API (`libguile.h`) plus many GDB internals: symbol/block/type/value APIs, extension hooks, objfiles, top-level control. It also contains a C++20/GCC compatibility workaround that forces `SCM_DEBUG_TYPING_STRICTNESS 0`.
- Integration role: acts as the shared private ABI for all `guile/*.c` modules. Most Guile-facing files depend on these declarations for registering functions, making smobs, converting errors, and interacting with GDB objects.
- Risks: the Guile/GDB exception boundary is delicate. Comments explicitly warn that Guile-facing code must avoid destructors unless wrapped because Guile exceptions use SJLJ. Misusing `gdbscm_wrap` or throwing raw GDB exceptions across Guile can corrupt control flow.
- Study notes: this file is the conceptual map of the Guile subsystem. The smob taxonomy and `gdbscm_wrap` pattern explain most design decisions in the implementation files.

## `sources/binutils-gdb/gdb/guile/guile.c`
- Purpose: top-level integration of Guile as a GDB extension language, including command registration, module initialization, bootstrapping of Scheme-side support, and fallback stubs when GDB is built without Guile.
- Important symbols/configuration: `extension_language_guile`; command handlers `guile_repl_command`, `guile_command`; extension ops tables `guile_extension_script_ops` and `guile_extension_ops`; init path `gdbscm_initialize` -> `call_initialize_gdb_module` -> `initialize_gdb_module` -> `initialize_scheme_side`; setting `gdbscm_print_excp` with enum values `none|full|message`; Scheme-exposed helpers like `gdbscm_execute_gdb_command`, `gdbscm_data_directory`, `gdbscm_gdb_version`.
- Dependencies: CLI command framework, extension-language framework, Guile C API, signal blocking helpers, and many subsystem initializers declared in `guile-internal.h`.
- Integration role: this is the bridge between core GDB and the whole Guile subsystem. It registers the language definition, installs `guile`/`guile-repl`/`set guile` commands, and loads `guile/gdb/boot.scm` from the data directory.
- Risks: initialization order matters. The file contains explicit workarounds for Guile/libgmp interaction, thread/finalizer behavior, and signal masking during initialization. Scheme-side boot failure degrades to “limited support” rather than hard failure, so partial initialization states must be tolerated.
- Study notes: `gdbscm_execute_gdb_command` is a key embedding hook because it lets Scheme call back into GDB CLI with `#:to-string` capture. The `#ifdef HAVE_GUILE` split is also important: command names always exist, but behavior becomes placeholder errors without Guile support.

## `sources/binutils-gdb/gdb/guile/guile.h`
- Purpose: small public header exposing the Guile extension-language definition and the command element for the `guile` command.
- Important symbols: `extension_language_guile`, `guile_cmd_element`.
- Dependencies: only includes `extension.h`; consumers do not need the full Guile private API.
- Integration role: provides the minimal linkage point from generic GDB code into the Guile subsystem.
- Risks: none visible beyond the fact that most functionality is intentionally hidden in private headers.
- Study notes: this header is deliberately tiny; the real internal contract is `guile-internal.h`.

## `sources/binutils-gdb/gdb/guile/scm-arch.c`
- Purpose: exposes GDB architecture objects and builtin architecture-dependent types to Guile as `<gdb:arch>` smobs.
- Important symbols: `struct arch_smob`; cache `arch_object_data` keyed by `gdbarch`; converters `arscm_scm_from_arch`, `arscm_get_gdbarch`; predicates/accessors `gdbscm_arch_p`, `gdbscm_current_arch`, `gdbscm_arch_name`, charset queries, and a family of builtin type accessors like `gdbscm_arch_int_type`, `gdbscm_arch_uint64_type`.
- Dependencies: `gdbarch`, `builtin_type`, charset helpers, and Guile smob registration utilities from `guile-internal.h`.
- Integration role: gives Scheme scripts stable access to architecture identity and canonical primitive types, reusing one protected SCM object per `gdbarch`.
- Risks: cached SCM objects are permanently protected and live for the session, which is intentional but means this layer assumes `gdbarch` lifetime spans the process.
- Study notes: the design mirrors other Guile object wrappers: make a smob, cache it in a GDB registry keyed by the underlying object, and expose simple Scheme procedures around core accessors.

## `sources/binutils-gdb/gdb/guile/scm-auto-load.c`
- Purpose: implements Guile-script auto-load configuration and reporting.
- Important symbols/configuration: boolean `auto_load_guile_scripts`; `gdbscm_auto_load_enabled`; CLI hooks `show_auto_load_guile_scripts`, `info_auto_load_guile_scripts`; initializer `gdbscm_initialize_auto_load`.
- Dependencies: `auto-load.h`, objfile/program-space state, command registration helpers, and `extension_language_guile`.
- Integration role: this is the Guile-specific implementation behind `set/show/info auto-load guile-scripts`, wiring Guile into GDB’s generic auto-load framework.
- Risks: the help text correctly flags security implications for untrusted inferiors; this module only controls the switch, not policy enforcement details.
- Study notes: very small but important for operational behavior, because it is the main user-visible control over automatic execution of Guile code.

## `sources/binutils-gdb/gdb/guile/scm-block.c`
- Purpose: exposes lexical blocks and block-symbol iteration to Guile, with invalidation when backing objfiles disappear.
- Important symbols: `block_smob` wraps `const struct block *` plus `objfile *`; `block_syms_progress_smob` stores `block_iterator` state for iterators; objfile-keyed cache `bkscm_objfile_data_key`; constructors/converters `bkscm_scm_from_block`, `bkscm_scm_to_block`; validity checks `bkscm_is_valid`; Scheme APIs for block properties (`block-start`, `block-end`, `block-function`, `block-superblock`, `block-global-block`, `block-static-block`, predicates), eager symbol listing `block-symbols`, iterator creation `make-block-symbols-iterator`, and address lookup `lookup-block`.
- Dependencies: `block`, `dictionary`, `objfiles`, `symtab`, source lookup (`find_compunit_symtab_for_pc`, `block_for_pc`), and Guile iterator/smob helpers.
- Integration role: gives Guile scripts structured access to lexical scopes and symbol dictionaries while preserving object identity (`eq?`) and handling objfile lifetime correctly.
- Risks: block validity is external and can disappear when objfiles are freed, so every path must guard against stale objects. Iterator progress objects also depend on the wrapped block staying valid across iteration.
- Study notes: this file is a good example of the Guile wrapper pattern for transient GDB objects: cache by underlying pointer, invalidate on objfile teardown, and surface both list-style and iterator-style traversal APIs.
