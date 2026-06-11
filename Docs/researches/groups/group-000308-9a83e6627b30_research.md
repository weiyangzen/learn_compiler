## `sources/binutils-gdb/gdb/frv-tdep.c`
- Purpose: FR-V target backend for GDB. It defines register layout, ABI/variant selection, pseudo-register handling, prologue analysis, frame unwinding, breakpoint rules, inferior call setup, return-value conventions, FDPIC function-pointer handling, and final `gdbarch` registration.
- Important symbols/configuration: `frv_gdbarch_tdep` stores ABI, GPR/FPR counts, hw watch/breakpoint counts, and register-name table. `new_variant`, `set_variant_num_gprs`, `set_variant_num_fprs`, `set_variant_abi_fdpic`, and `set_variant_scratch_registers` build per-machine variants. `frv_register_sim_regno` maps GDB regnums to simulator regnums. `frv_break_insn` and `frv_adjust_breakpoint_address` encode FR-V breakpoint semantics for packed VLIW bundles.
- Dependencies: heavy on GDB frame/regcache/gdbarch APIs, FR-V simulator constants (`sim-regno.h`, `sim/sim-frv.h`), ELF FR-V flags (`elf/frv.h`), FDPIC helpers declared in `frv-tdep.h`, and solib/TLS hooks via `solib-frv.h`.
- Integration role: `frv_gdbarch_init` selects machine-specific register counts from `bfd_arch_info->mach`, reads ELF flags for FDPIC/FR450 scratch-register features, wires frame unwinder/base, breakpoint ops, pseudo-register access, return-value logic, dummy-call support, FDPIC function-pointer conversion, solib ops, and TLS load-module lookup. `INIT_GDB_FILE` registers the backend for `bfd_arch_frv`.
- Risks: prologue parsing is handwritten around many instruction bitmasks and comments; it is brittle against compiler/codegen changes and intentionally heuristic when SAL info is missing. Several paths depend on exact register numbering and raw packet layout. Some simulator mappings explicitly leave ACC/ACCG unsupported (`FIXME`), so simulator integration is partial.
- Study notes: the unwind path centers on `frv_analyze_prologue` + `frv_unwind_cache`; inferior calling centers on `frv_push_dummy_call`; FDPIC-specific behavior is split across loadmap access, function-descriptor synthesis, and GOT setup.

## `sources/binutils-gdb/gdb/frv-tdep.h`
- Purpose: FR-V target declarations shared across the backend and related FDPIC/solib code.
- Important symbols/configuration: `enum frv_abi` distinguishes `FRV_ABI_EABI` vs `FRV_ABI_FDPIC`. The large register-number enum defines the ABI-visible register ordering, including pseudo-registers `iacc0` and `accg0..7`; comments warn this ordering affects the remote protocol.
- Dependencies: exposes `CORE_ADDR`, `gdbarch`, and `objfile`-related interfaces without implementation.
- Integration role: provides the public hooks used by `frv-tdep.c` and likely FR-V FDPIC/solib support: `frv_abi`, `frv_fdpic_loadmap_addresses`, `frv_fdpic_find_global_pointer`, `frv_fdpic_find_canonical_descriptor`, and `frv_fetch_objfile_link_map`.
- Risks: changing register numbers is ABI/protocol-sensitive; pseudo-register numbering depends on `frv_num_regs`, so any insertion shifts downstream values.
- Study notes: use this header as the canonical map for FR-V regnums before reading the C implementation.

## `sources/binutils-gdb/gdb/ft32-tdep.c`
- Purpose: FT32 target backend for GDB. It defines registers/types, prologue decoding, frame unwinding, return-value handling, address-space semantics, and `gdbarch` initialization.
- Important symbols/configuration: `ft32_frame_cache` tracks frame base/pc/frame size/saved registers/SP and whether a `LINK` established the frame. `RAM_BIAS` models FT32 RAM-vs-flash address spaces. `ft32_fetch_instruction` expands compressed shortcodes using `ft32_decode_shortcode`. `ft32_analyze_prologue` recognizes `PUSH`, calls to helper prologs (`__prolog_$rNN`), and `LINK`.
- Dependencies: uses `opcode/ft32.h` instruction macros, simulator reg numbering from `sim/sim-ft32.h`, GDB frame/gdbarch/value/type APIs, and overlay support (`simple_overlay_update`).
- Integration role: `ft32_gdbarch_init` creates a custom PC type as a function pointer in flash address class, installs register metadata, return-value logic, pointer-to-address conversion, address-class mappings, prologue skipper, breakpoint ops, frame base/unwinders, and overlay updating. `INIT_GDB_FILE` registers it for `bfd_arch_ft32`.
- Risks: prologue analysis assumes specific helper symbol names (`__prolog_$rNN`) and a limited instruction set pattern; stripped binaries or altered codegen reduce unwind quality. `ft32_extract_return_value`/`store_return_value` only model up to 8-byte register returns. Address translation relies on `TYPE_ADDRESS_CLASS_1` and `RAM_BIAS`, so incorrect DWARF address classes could mis-resolve pointers.
- Study notes: the FT32 backend is smaller and more opinionated than FR-V; the main architecture-specific ideas are compressed instruction decoding and the explicit flash/RAM split.

## `sources/binutils-gdb/gdb/ft32-tdep.h`
- Purpose: FT32 target-private `gdbarch` extension type.
- Important symbols/configuration: `ft32_gdbarch_tdep` only stores `pc_type`, a pointer-to-function type used when reporting the PC register.
- Dependencies: includes `gdbarch.h` and relies on GDB’s `gdbarch_tdep_base`.
- Integration role: consumed by `ft32-tdep.c` during `gdbarch` construction and register typing.
- Risks: minimal surface area; main sensitivity is that `pc_type` must stay consistent with FT32 address-space semantics.
- Study notes: this header is intentionally tiny; most FT32 behavior lives entirely in the `.c` file.

## `sources/binutils-gdb/gdb/gcore-1.in`
- Purpose: installed `gcore` shell wrapper that launches GDB in batch mode, attaches to one or more PIDs, and runs the `gcore` command.
- Important symbols/configuration: template vars `@PKGVERSION@`, `@VERSION@`, `@GDB_TRANSFORM_NAME@`; options `-a`, `-o`, `-g`, `-d`, help/version flags. On Linux, `-a` toggles `set use-coredump-filter off` and `set dump-excluded-mappings on`.
- Dependencies: shell utilities (`uname`, `dirname`, `basename`, `which`), filesystem checks, and an installed GDB binary.
- Integration role: front-end CLI around the in-process `gcore` command from GDB. It also disables debuginfod and pagination for deterministic batch behavior.
- Risks: path resolution depends on `which` and shell invocation mode; `which` is not universally robust. It breaks on first failed PID and only checks readability of the output file. Quoting is generally careful, but the script assumes a POSIX shell environment and specific GDB commands.
- Study notes: useful when tracing user-facing `gcore` behavior; the actual core-writing logic is in `gcore.c` and `gcore-elf.c`.

## `sources/binutils-gdb/gdb/gcore-elf.c`
- Purpose: generic ELF core-note construction helpers, focused on per-thread register notes and optional target-description notes.
- Important symbols/configuration: `gcore_elf_collect_regset_section_cb_data` bundles regcache, output BFD, ptid/LWP, stop signal, and note buffers. `gcore_elf_collect_regset_section_cb` iterates `gdbarch` regset sections, collecting bytes via `regset->collect_regset` and appending either `.reg`/`PRSTATUS` or generic register notes.
- Dependencies: ELF note writers from BFD (`elfcore_write_prstatus`, `elfcore_write_register_note`), regset iteration via `gdbarch_iterate_over_regset_sections`, target description XML via `tdesc_get_features_xml`.
- Integration role: `gcore_elf_build_thread_register_notes` fetches a thread’s registers and serializes them into ELF notes; `gcore_elf_make_tdesc_note` appends `.gdb-tdesc` when XML exists.
- Risks: callbacks abort silently by setting `abort_iteration` when note allocation fails; callers must honor resulting null note data. `.reg` is hard-coded as special PRSTATUS handling. Variable-size regsets are allowed, but correctness depends on regset-provided `collect_size`.
- Study notes: this file is the generic bridge between per-arch regset definitions and ELF note emission.

## `sources/binutils-gdb/gdb/gcore-elf.h`
- Purpose: declarations for generic ELF core-note builders.
- Important symbols/configuration: `gcore_elf_build_thread_register_notes` and `gcore_elf_make_tdesc_note`.
- Dependencies: BFD wrapper types, GDB signal enum, and `gcore.h`.
- Integration role: shared API for corefile-producing code that wants ELF-format notes without embedding the implementation.
- Risks: note-buffer ownership is pointer-based (`unique_xmalloc_ptr<char>` plus `int *note_size`), so callers must follow the mutation protocol correctly.
- Study notes: the interface is intentionally narrow: one function for thread reg notes, one for target-description notes.

## `sources/binutils-gdb/gdb/gcore.c`
- Purpose: main in-process corefile generation implementation behind the `generate-core-file` / `gcore` command.
- Important symbols/configuration: `create_gcore_bfd`, `write_gcore_file`, `gcore_command`, `gcore_memory_sections`, `gcore_find_signalled_thread`. Sparse-output tuning uses `SPARSE_BLOCK_SIZE` and `MAX_COPY_BYTES`. Memory-section discovery can come from `gdbarch_find_memory_regions`, target hooks, or `objfile_find_memory_regions`.
- Dependencies: BFD/ELF, target memory/register/core hooks, frame unwinding, inferior function calls (`call_function_by_hand` for `sbrk`), solib filtering, auxv page size, CLI command registration, and architecture memtag hooks.
- Integration role: creates the output BFD, asks arch/target code for note data, builds load/note sections, records program headers, copies memory and memory-tag contents, and exposes the CLI command. Fallback region discovery can synthesize stack and heap segments from frames/`sbrk`.
- Risks: sparse-writing logic assumes some later write will extend file size correctly; the note section currently satisfies that assumption. Heap derivation depends on calling inferior `sbrk` and a simple memory-layout model. `gcore_copy_callback` zero-fills unreadable pages inside readable mappings, which is pragmatic but may hide partial-read problems. Load-section elision relies on matching objfile sections and may miss edge cases.
- Study notes: key reading path is `gcore_memory_sections` -> `make_output_phdrs` -> `gcore_copy_callback`; key policy path is how region discovery falls back across arch/target/objfile sources.

## `sources/binutils-gdb/gdb/gcore.h`
- Purpose: public declarations for GDB corefile support.
- Important symbols/configuration: `create_gcore_bfd`, `write_gcore_file`, `objfile_find_memory_regions`, `gcore_find_signalled_thread`.
- Dependencies: memory-region callback type and BFD wrapper API.
- Integration role: shared header for targets/architectures that participate in core generation.
- Risks: small interface, but `objfile_find_memory_regions` exposes a fallback policy that callers may depend on.
- Study notes: use this header to find the top-level extension points around `gcore`.

## `sources/binutils-gdb/gdb/gdb-demangle.c`
- Purpose: GDB-side demangling settings and `demangle` CLI command.
- Important symbols/configuration: global toggles `demangle` and `asm_demangle`; `current_demangling_style_string`; dynamically built `demangling_style_names` from `libiberty_demanglers`. `set_demangling_command` validates the selected style and updates `current_demangling_style`.
- Dependencies: GDB CLI command framework, libiberty demangler tables/current-style globals from `demangle.h`, and language-specific demangling via `language_defn::demangle_symbol`.
- Integration role: registers `set/show demangle`, `set/show asm-demangle`, `set/show demangle-style`, and `demangle [-l LANGUAGE] [--] NAME`. `is_cplus_marker` centralizes accepted internal-name marker chars.
- Risks: `set_demangling_command` assumes the enum command only offers valid styles and asserts on failure. Marker detection intentionally ignores `_` even though some targets use it. The command errors if a symbol cannot be demangled instead of returning raw text.
- Study notes: command parsing is lightweight; style auto-selection is mostly delegated to libiberty/global demangler state.

## `sources/binutils-gdb/gdb/gdb-demangle.h`
- Purpose: public demangling globals and helper declaration.
- Important symbols/configuration: exported booleans `demangle` and `asm_demangle`, plus `is_cplus_marker(int)`.
- Dependencies: none beyond standard GDB headers in users.
- Integration role: lets other code check current demangling policy before printing symbols or parsing candidate C++-mangled names.
- Risks: global mutable flags affect display behavior process-wide.
- Study notes: very small API; behavior is implemented in `gdb-demangle.c`.

## `sources/binutils-gdb/gdb/gdb-gdb.gdb.in`
- Purpose: startup command script for debugging GDB with GDB.
- Important symbols/configuration: sets a one-time guard variable `$gdb_init_done`, lowers complaints to 1, sets breakpoints on `internal_error_loc` and `info_command`, custom prompt `(top-gdb)`, defines `pdie` helper for calling `die->dump`, and installs several `skip -rfu` rules for trivial template functions.
- Dependencies: GDB command language and symbols/functions present in a GDB binary built with those names.
- Integration role: convenience environment for developers debugging the debugger itself.
- Risks: breakpoint/function names are source- and build-dependent; if symbols change, parts of the script silently lose value. The `info_command` breakpoint rewrites behavior in a way that is useful for self-debugging but surprising outside that context.
- Study notes: this is a developer ergonomics file, not runtime product logic.

## `sources/binutils-gdb/gdb/gdb-gdb.py.in`
- Purpose: Python pretty-printers and helpers for debugging GDB internals inside GDB.
- Important symbols/configuration: `TypeFlag`/`TypeFlagsPrinter` decode `type_instance_flag_value`; `StructTypePrettyPrinter` and `StructMainTypePrettyPrinter` pretty-print `struct type` / `main_type`; `CoreAddrPrettyPrinter`, `IntrusiveListPrinter`, and `HtabPrinter` cover common internal containers. `type_lookup_function` dispatches by type tag/name; `register_pretty_printer` installs it.
- Dependencies: GDB Python API (`gdb`), Python object introspection over C++ templates/unions, and knowledge of GDB internal type layouts.
- Integration role: auto-loadable helper for a GDB objfile or manually loaded script; improves inspection of type system structures, intrusive lists, and hash tables.
- Risks: tightly coupled to exact internal field names (`m_instance_flags`, `flds_bnds`, `type_specific_field`, etc.). Layout or enum changes will degrade output or break lookups. There are broad `except:` clauses around enum lookup, so failure is tolerated but partially silent.
- Study notes: good reference for how GDB’s internal `struct type` and `main_type` are expected to look from the debugger’s perspective.

## `sources/binutils-gdb/gdb/gdb.c`
- Purpose: CLI GDB process entry point.
- Important symbols/configuration: `main` asserts the first `is_main_thread()` call occurs on the main thread, zero-initializes `captured_main_args`, sets `argc/argv`, selects `INTERP_CONSOLE`, and calls `gdb_main`.
- Dependencies: `main.h`, interpreter selection, and main-thread utilities.
- Integration role: thin wrapper from host process startup into the shared main initialization path.
- Risks: intentionally minimal; the assert makes main-thread initialization ordering explicit.
- Study notes: most real startup logic is elsewhere; this file is mainly a boundary adapter.

## `sources/binutils-gdb/gdb/gdb_bfd.c`
- Purpose: GDB’s BFD wrapper layer providing reference counting, caching/sharing, thread safety, section mapping, target-memory/fileio-backed BFDs, cached symbol tables, CRCs, diagnostics, and maintenance commands.
- Important symbols/configuration: global recursive mutex `gdb_bfd_mutex`; per-BFD state `gdb_bfd_data`; per-section state `gdb_bfd_section_data`; sharing toggle `bfd_sharing`; debug toggle `debug_bfd_cache`; cache `gdb_bfd_cache`; bookkeeping set `all_bfds`. Wrapper classes `target_buffer` and `target_fileio_stream` implement `gdb_bfd_iovec_base`. `gdb_bfd_canonicalize_symtab` caches symbol vectors and errors.
- Dependencies: libbfd, target file I/O, target memory reading, GDB registries/ref_ptr utilities, mmap when available, CLI maintenance framework, and exception-catching helpers so C callbacks do not see C++ exceptions.
- Integration role: central abstraction for nearly all BFD use in GDB. It normalizes ownership via `gdb_bfd_ref_ptr`, allows `target:` pseudo-paths, caches identical file opens, maps section contents efficiently, tracks archive/inclusion lifetime relationships, and installs a deduplicating BFD error handler.
- Risks: cache identity is based on filename + stat metadata, so unusual filesystem behaviors could alias or miss sharing. Several facilities depend on `bfd_usrdata`; external raw BFD use can bypass invariants. mmap path must carefully track map address/length. The symbol-table cache intentionally retains memory to avoid repeated `bfd_canonicalize_symtab` cost. Error suppression is per-inferior and only suppresses repeats after first print.
- Study notes: key lifecycle path is `gdb_bfd_open`/`gdb_bfd_ref`/`gdb_bfd_unref`; key interop path is `gdb_bfd_openr_iovec`; key performance paths are section mapping and symtab caching.

## `sources/binutils-gdb/gdb/gdb_bfd.h`
- Purpose: public interface for GDB’s BFD wrapper subsystem.
- Important symbols/configuration: `TARGET_SYSROOT_PREFIX`, refcount API (`gdb_bfd_ref`, `gdb_bfd_unref`), `gdb_bfd_ref_ptr`, open helpers, section mapping/CRC helpers, iovec abstraction `gdb_bfd_iovec_base`, section-range adapters, stat/mtime wrappers, and cached symtab API.
- Dependencies: GDB registry, byte-vector, function-view, ref_ptr, iterator helpers, and BFD types.
- Integration role: standardizes how other GDB code should open/cache/map/query BFDs and discourages direct raw BFD usage for cached operations like symtab canonicalization.
- Risks: some APIs transfer subtle ownership and filename normalization rules, especially `gdb_bfd_open` with `target:` prefixes and `gdb_bfd_mark_parent`/`gdb_bfd_record_inclusion`.
- Study notes: this header captures the intended “safe BFD usage” contract inside GDB.

## `sources/binutils-gdb/gdb/gdb_buildall.sh`
- Purpose: shell script to configure and build one GDB tree with `--enable-targets=all`, then iterate through every runtime architecture reported by `set architecture` and run `maint print architecture`.
- Important symbols/configuration: options `--bfd64`, `--clean`, `-e`, `--force`, `-j`; environment locale forced to `C`; build dir `${builddir}/ALL`; configure warning options derive from `gdbopts`/`simopts`.
- Dependencies: POSIX shell, `make`, `sed`, `grep`, `tail`, `addr2line`, a buildable source tree, and an installed/just-built `gdb/gdb`.
- Integration role: maintainer/developer validation script for broad target enablement and smoke testing of per-architecture initialization.
- Risks: output parsing is text-fragile; it depends on exact `set architecture` output formatting. It assumes build artifacts and helper tools are present and that `addr2line` can symbolize the local binary. Error detection looks for `internal-error` strings and empty output only.
- Study notes: unlike `gdb_mbuild.sh`, this script builds one “all targets” binary and validates runtime target switching.

## `sources/binutils-gdb/gdb/gdb_curses.h`
- Purpose: portability wrapper around curses/term headers.
- Important symbols/configuration: undefines MinGW `MOUSE_MOVED` and `KEY_EVENT` conflicts; defines `NOMACROS`/`NCURSES_NOMACROS` to suppress problematic macros like `clear`; conditionally includes the best available curses header and optionally `term.h`; provides `extern "C" int tgetnum(const char *)` when no termcap header exists.
- Dependencies: configure-time `HAVE_*` feature macros and platform header behavior.
- Integration role: single include point for TUI/terminal code to avoid platform-specific preprocessor clutter.
- Risks: correctness depends on configure probes matching the actual system headers. Macro undefines are targeted workarounds and may need expansion on new platforms.
- Study notes: this file exists to contain platform damage from legacy curses/Windows headers.

## `sources/binutils-gdb/gdb/gdb_expat.h`
- Purpose: small portability wrapper around Expat headers.
- Important symbols/configuration: includes `<expat.h>` and backfills `XML_STATUS_OK`, `XML_STATUS_ERROR`, and `XMLCALL` for older Expat versions.
- Dependencies: Expat presence.
- Integration role: lets GDB XML consumers compile against older/newer Expat versions without scattered compatibility checks.
- Risks: narrow shim only; assumes old-version compatibility is limited to these macros.
- Study notes: straightforward compatibility header.

## `sources/binutils-gdb/gdb/gdb_mbuild.sh`
- Purpose: multi-build maintainer script that configures/builds/tests many maintained target configurations listed in `gdb/MAINTAINERS`.
- Important symbols/configuration: options `-j`, `-k`, `--keep`, `-e`, `-f`, `-v`; locale forced to `C`; parses targets and per-target warning options from `MAINTAINERS`; helper functions `fail` and `log`; optional retention of build dirs or collapsed log files.
- Dependencies: POSIX shell, `make`, `sed`, `grep`, `addr2line`, `MAINTAINERS` formatting, and a working configure/build system.
- Integration role: bulk CI-like smoke harness for per-target configure/build/run checks. For each target it configures, builds `all-gdb`, runs `maint print architecture`, detects core dumps/internal errors, and rewrites logs to be path/address-stable.
- Risks: parsing `MAINTAINERS` is format-sensitive. Some options (`-b | -c`) are parsed but not meaningfully used for parallel build orchestration. Error handling sometimes kills the whole shell via `kill $$`. Log normalization assumes GNU-like tool behavior.
- Study notes: this script is complementary to `gdb_buildall.sh`: many per-target builds versus one all-target build.

## `sources/binutils-gdb/gdb/gdb_proc_service.h`
- Purpose: GDB-local fallback wrapper for `proc_service` integration.
- Important symbols/configuration: includes generic definitions from `gdbsupport/gdb_proc_service.h` and defines GDB’s `ps_prochandle` carrying a `thread_info *thread` used for memory reads.
- Dependencies: proc-service consumer code and `thread_info`.
- Integration role: provides the process-handle shape expected by libthread_db/proc_service-style code when the system lacks its own `<proc_service.h>`.
- Risks: minimal structure; semantics of which LWP/thread is used for reads matter to consumers.
- Study notes: thin compatibility layer, not an implementation file.

## `sources/binutils-gdb/gdb/gdb_vfork.h`
- Purpose: tiny portability wrapper for `<vfork.h>`.
- Important symbols/configuration: includes `<vfork.h>` only when `HAVE_VFORK_H`.
- Dependencies: configure-time probe.
- Integration role: allows source files to include one stable header regardless of platform support.
- Risks: trivial; behavior is entirely driven by configure.
- Study notes: pure portability shim.

## `sources/binutils-gdb/gdb/gdb_wchar.h`
- Purpose: portability layer for wide-character and iconv handling inside GDB.
- Important symbols/configuration: distinguishes full wchar+iconv systems, narrow-char fallback systems, and “phony iconv” systems. Defines `gdb_wchar_t`, `gdb_wint_t`, wrapper macros like `gdb_wcslen`, `gdb_iswprint`, `gdb_btowc`, `gdb_WEOF`, `LCST`, and the `INTERMEDIATE_ENCODING` selection logic. On Apple and ISO-10646 hosts it uses `intermediate_encoding()`.
- Dependencies: configure probes for iconv/wchar support, libc/libiconv behavior, host charset helpers, and an external `intermediate_encoding()` implementation when selected.
- Integration role: centralizes character-conversion policy so the rest of GDB can code against `gdb_*` abstractions instead of raw platform-specific wchar/iconv details.
- Risks: this is portability-critical and platform-quirk-heavy. Comments explicitly note broken or partial host implementations, including macOS Sonoma behavior. The fallback path may degrade non-ASCII output to escapes.
- Study notes: read this header before investigating encoding/display code; it defines the contract GDB uses for character-width portability.
