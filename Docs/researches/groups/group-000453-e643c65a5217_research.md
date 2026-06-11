## `sources/binutils-gdb/gprof/configure.ac`
Purpose: Autoconf entrypoint for `gprof`; derives package version from `../bfd/version.m4`, generates `gconfig.h`, and wires automake/libtool/gettext/test conditionals.

Important configuration: probes `sys/time.h`, `sys/gmon_out.h`, `setitimer`, `fabs` in `-lm`, and a specific `getopt` prototype shape (`HAVE_DECL_GETOPT`). `NATIVE` is enabled only when host==target and a locally built `tst-gmon` produces `gmon.out`, which directly gates testsuite coverage.

Dependencies/integration: reuses BFD-side macros (`ACX_LARGEFILE`, `AM_BINUTILS_WARNINGS`, gettext sister dir, GNU make jobserver). Outputs `Makefile`, `testsuite/Makefile`, and `po/Makefile.in`.

Risks/study notes: test enablement is runtime-sensitive and compiler-flag-sensitive (`-pg -fno-omit-frame-pointer`), so CI behavior depends on profiling support, not just build success.

## `sources/binutils-gdb/gprof/corefile.c`
Purpose: loads the profiled executable via BFD, discovers `.text`, imports symbols/debug info, optionally reads an external symbol table or function-mapping file, and creates the internal symbol table used by profile analysis.

Important symbols: globals `core_bfd`, `core_debug_bfd`, `core_text_sect`, `core_text_space`, `offset_to_code`, `symbol_map`, `symbol_map_count`; key entry points are `core_init`, `core_get_text_space`, `core_create_function_syms`, `core_create_line_syms`, `core_create_syms_from`, and `find_call`. `open_separated_debug_file` follows `.gnu_debuglink`, `.gnu_debugaltlink`, and build-id links, then uses the debug BFD for symtab/line lookup.

Dependencies/integration: tightly coupled to BFD (`bfd_openr`, `bfd_canonicalize_symtab`, `bfd_find_nearest_line`, arch/flavour queries), `symtab`, `source`, `hist`, and arch-specific scanners (`i386_find_call`, `mips_find_call`, etc.). `core_create_line_syms` depends on histogram ordering hint `gmon_histograms_first` to limit address scanning.

Risks/study notes: parsing of mapping and external symbol files is permissive but line-oriented and fragile; malformed input exits immediately. `read_function_mappings` sets `is_first` before `qsort`, so “first symbol in file” depends on original file order and remains attached after name sort. Line-level symbol generation can be expensive because it may walk the full text range at instruction granularity.

## `sources/binutils-gdb/gprof/corefile.h`
Purpose: public interface for executable/core-image handling and symbol extraction.

Important symbols: `struct function_map`, globals for `symbol_map`, `core_bfd`, `core_text_sect`, `core_text_space`, `offset_to_code`, plus prototypes for symbol-table construction helpers.

Dependencies/integration: exposes state shared across `gprof.c`, `gmon_io.c`, call scanners, and `symtab.c`.

Risks/study notes: this header exports mutable global state rather than opaque handles, so ordering and initialization discipline matter across the whole tool.

## `sources/binutils-gdb/gprof/dep-in.sed`
Purpose: post-processes dependency output into Makefile-friendly form.

Important transforms: joins backslash-continued lines, normalizes placeholders like `@INCDIR@`, `@BFDDIR@`, strips source/object dir prefixes, removes intl header noise, and rewrites the result into a backslash-continued variable assignment-like format.

Dependencies/integration: used by the build system, not runtime code; assumes specific placeholder tokens from surrounding make/autoconf machinery.

Risks/study notes: brittle to format changes in compiler dependency output or placeholder naming.

## `sources/binutils-gdb/gprof/gconfig.in`
Purpose: autoheader template for `gconfig.h`, defining feature-test and package macros consumed by `gprof.h` and platform code.

Important configuration: NLS flags, header/function probes (`HAVE_SETITIMER`, `HAVE_SYS_GMON_OUT_H`, etc.), package identity macros, and system extension macros (`_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_DARWIN_USE_64_BIT_INODE`).

Dependencies/integration: generated from `configure.ac`; included after BFD headers in `gprof.h`.

Risks/study notes: feature macros influence ABI-visible libc behavior and must be consistent with the full binutils build.

## `sources/binutils-gdb/gprof/gen-c-prog.awk`
Purpose: code generator that turns text input into C functions which emit fixed text via `fputs`.

Important symbols: expects AWK variables `FILE` and `FUNCTION`; groups contiguous records by function name and emits one `void FUNCTION(FILE *)` per group.

Dependencies/integration: used for generated “blurb”/help-style C sources; includes `ansidecl.h`.

Risks/study notes: generation logic depends on quoted-field splitting (`FS="\""`), so input format must be exact.

## `sources/binutils-gdb/gprof/gmon.h`
Purpose: format/constants header for classic BSD-style `gmon.out` profiling data.

Important symbols: header-size macros for 32/64-bit BSD variants, `GMONVERSION`, `HISTCOUNTER`, `HISTFRACTION`, `HASHFRACTION`, `ARCDENSITY`, `MINARCS`, `struct tostruct`, and rounding macros.

Dependencies/integration: used by `gmon_io.c` when reading/writing old BSD formats.

Risks/study notes: some size decisions key off host compiler macros (`__alpha__`, `__osf__`), which the file itself notes is problematic for cross `gprof`.

## `sources/binutils-gdb/gprof/gmon_io.c`
Purpose: low-level and format-aware I/O for `gmon.out` files, including GNU tagged format and old BSD/4.4BSD formats.

Important symbols: `gmon_input`, `gmon_file_version`, `gmon_histograms_first`; helpers for endian/size-aware reads and writes (`gmon_io_read_vma`, `gmon_io_write_vma`, raw arc helpers); top-level `gmon_out_read` and `gmon_out_write`. Pointer size/signedness are derived from `core_bfd`, so profile decoding follows the profiled binary’s ABI.

Dependencies/integration: depends on initialized `core_bfd`; delegates record handling to `hist_read_rec`, `cg_read_rec`, `bb_read_rec`, `cg_tally`, and writers in histogram/callgraph/basic-block modules. Uses `gmon_out.h` for tagged format and `gmon.h` for legacy layout.

Risks/study notes: format auto-detection is heuristic after the initial header read. Old BSD handling assumes histogram compatibility across merged files and treats mismatches as fatal. Cross-endian/cross-ABI correctness rests on BFD’s architecture metadata.

## `sources/binutils-gdb/gprof/gmon_io.h`
Purpose: public declarations for `gmon.out` I/O state and helpers.

Important symbols: `INPUT_HISTOGRAM`, `INPUT_CALL_GRAPH`, `INPUT_BB_COUNTS`, global state flags, scalar/VMA read-write helpers, and top-level read/write functions.

Dependencies/integration: included by histogram/core/profile orchestration code.

Risks/study notes: the API is global-state-driven through `core_bfd`; callers must ensure `core_init` happened first.

## `sources/binutils-gdb/gprof/gmon_out.h`
Purpose: defines the GNU “magic cookie” `gmon.out` header and tagged record IDs.

Important symbols: `GMON_MAGIC`, `GMON_VERSION`, `struct gmon_hdr`, and `GMON_Record_Tag` with histogram/call-graph/basic-block tags.

Dependencies/integration: consumed by `gmon_io.c` and histogram/basic-block/call-graph record readers/writers.

Risks/study notes: header is explicitly “without padding”; binary compatibility depends on writing the exact raw bytes.

## `sources/binutils-gdb/gprof/gprof.c`
Purpose: main program entrypoint; parses CLI options, initializes symbol/profile state, reads one or more profile files, and dispatches output modes.

Important symbols/configuration: global option state (`ignore_static_funcs`, `line_granularity`, `file_format`, `output_style`, etc.), `long_options`, `usage`, `main`, `symtab_init`, `done`. `symtab_init` chooses symbol source precedence: external symbol table, line granularity, or function symbols from the executable.

Dependencies/integration: orchestrates `core_init`, `core_get_text_space`, `gmon_out_read/write`, `hist_assign_samples`, `cg_assemble`, output modules, source-search path handling, and symbol-ID filtering. Excludes profiling internals like `_mcount` by default.

Risks/study notes: some options modify arc data in place, so `--function-ordering` and `--file-ordering` are intentionally mutually exclusive. Output auto-selection depends on observed input record kinds. There is a likely formatting bug in the unknown file format error path (`fprintf` argument order looks reversed).

## `sources/binutils-gdb/gprof/gprof.h`
Purpose: central shared header for `gprof`, combining BFD/sysdep setup, generated config, global options, style/debug enums, and common constants.

Important symbols: output-style flags, debug masks, `File_Format`, `UNIT`, default filenames (`a.out`, `gmon.out`, `gmon.sum`), and global option declarations. Also redefines `_` to `gettext` under NLS and undefines BFD package macros before including `gconfig.h`.

Dependencies/integration: included almost everywhere; establishes the global-state model the rest of the tool uses.

Risks/study notes: because it includes BFD headers first and config later, macro ordering is deliberate. Many modules depend on globals declared here rather than explicit parameters.

## `sources/binutils-gdb/gprof/hertz.c`
Purpose: discovers the profiling clock frequency when not compile-time fixed.

Important symbols: `hertz()` tries `HERTZ`, then `setitimer`, then `sysconf(_SC_CLK_TCK)`, then DOS fallback `18`, else `HZ_WRONG`.

Dependencies/integration: used by `gmon_io.c` and histogram reporting/writing to interpret sample counts as time.

Risks/study notes: runtime `setitimer` probing is heuristic and platform-dependent; failure degrades to tick-based reporting.

## `sources/binutils-gdb/gprof/hertz.h`
Purpose: small interface for clock-frequency discovery.

Important symbols: `HZ_WRONG` sentinel and `hertz()` prototype.

Dependencies/integration: included by `gprof.c` and `gmon_io.c`.

Risks/study notes: none beyond the sentinel semantics driving fallback behavior elsewhere.

## `sources/binutils-gdb/gprof/hist.c`
Purpose: manages execution histograms: reading/writing histogram records, mapping bins to symbols, and printing the flat profile.

Important symbols: globals `histograms`, `num_histograms`, `hist_scale`, unit strings, `hist_read_rec`, `hist_write_hist`, `hist_assign_samples`, `hist_print`, `hist_check_address`, `hist_clip_symbol_address`. `scale_and_align_entries` adjusts function entry bins using `offset_to_code`; `hist_assign_samples_1` apportions each bin across overlapping symbols.

Dependencies/integration: tied to `gmon_io`, `symtab`, `corefile`, `sym_ids`, output helpers, and generated `flat_blurb`. Uses `core_bfd` endianness and executable text layout.

Risks/study notes: overlapping histogram ranges are fatal unless exactly identical; merged histograms must agree on units/scale. Sample attribution depends on sorted symbol ranges and can be sensitive around entry-point alignment and sparse/gapped symbol tables.

## `sources/binutils-gdb/gprof/hist.h`
Purpose: public histogram data model and operations.

Important symbols: `struct histogram`, globals for histogram storage and scale, and APIs for read/write/assignment/checking/clipping.

Dependencies/integration: shared by `gmon_io`, `corefile`, and arch-specific call scanning.

Risks/study notes: `sample` is stored as `int *` in memory though file bins are 16-bit `UNIT`s; callers should not assume on-disk width.

## `sources/binutils-gdb/gprof/i386.c`
Purpose: architecture-specific static direct-call discovery for i386 when `-c`/static-call-graph mode is enabled.

Important symbols: `i386_iscall` detects opcode `0xe8`; `i386_find_call` scans `.text`, decodes rel32 call targets, validates them against histogram-covered addresses and symbol-table entries, and adds zero-count arcs.

Dependencies/integration: uses `core_text_space`, `core_text_sect`, `core_bfd`, `hist_check_address`, `sym_lookup`, `arc_add`.

Risks/study notes: only direct near calls are recognized; indirect calls and other call encodings are ignored, so static call-graph completeness is intentionally partial.

## `sources/binutils-gdb/gprof/mips.c`
Purpose: MIPS static call scanner.

Important symbols: `mips_find_call` recognizes `jal` and `jalr`; direct `jal` targets are resolved to symbols, while `jalr` records an arc to a synthetic `<indirect child>` symbol initialized once.

Dependencies/integration: same scanner pipeline as other arches; depends on BFD word reads and the shared symbol/call-graph machinery.

Risks/study notes: target reconstruction for `jal` uses the current PC high bits; correctness follows standard MIPS encoding assumptions. All indirect calls are collapsed into one synthetic child.

## `sources/binutils-gdb/gprof/po/POTFILES.in`
Purpose: gettext extraction manifest for translatable source files.

Important symbols/configuration: enumerates C and header files contributing marked strings.

Dependencies/integration: feeds the `po` tooling driven by gettext/autotools.

Risks/study notes: omissions here mean untranslated strings even if `_()` is used in code.

## `sources/binutils-gdb/gprof/search_list.c`
Purpose: appends path-list entries into a linked search list.

Important symbols: `search_list_append` splits on `PATH_SEP_CHAR`, allocates variable-sized nodes, and preserves append order.

Dependencies/integration: used for source lookup (`-I`, `GPROF_PATH`) and any other path search lists.

Risks/study notes: empty path components are preserved as zero-length strings rather than normalized.

## `sources/binutils-gdb/gprof/search_list.h`
Purpose: declares the path-list abstraction and host-dependent separator.

Important symbols: `PATH_SEP_CHAR`, `Search_List_Elem`, `Search_List`, and `search_list_append`.

Dependencies/integration: used by `source.c`, `gprof.c`, and other modules that gather search paths.

Risks/study notes: DOS/Windows separator handling is compile-time, not runtime.

## `sources/binutils-gdb/gprof/source.c`
Purpose: tracks source files referenced by debug info and emits annotated source output.

Important symbols: globals `create_annotation_files`, `src_search_list`, `first_src_file`; lookup helpers `source_file_lookup_path/name`; `annotate_source` opens the source file, searches alternative paths/name-only matches, and writes annotated output either to stdout or `*-ann` files.

Dependencies/integration: uses `Search_List`, filename helpers, `first_output`, and user option flags like `print_path`. The annotation callback is injected by higher-level output code.

Risks/study notes: source resolution is heuristic and may fall back from full path to basename. Output file creation has DOS-specific collision logic for 8.3 filenames. Missing source is non-fatal for annotation requests but reported to stderr.

## `sources/binutils-gdb/gprof/source.h`
Purpose: public source-file descriptor and annotation API.

Important symbols: `Source_File` fields for filename, call count, per-line storage, plus global source options/search state and lookup/annotation prototypes.

Dependencies/integration: used by symbol parsing, line-granularity reporting, and annotated-source generation.

Risks/study notes: `line` is intentionally usage-dependent `void **`, so ownership and layout are defined elsewhere.

## `sources/binutils-gdb/gprof/sparc.c`
Purpose: SPARC static direct-call scanner.

Important symbols: `CALL` opcode mask and `sparc_find_call`, which scans 4-byte instructions, decodes relative call destinations, and adds arcs when a destination matches a symbol exactly.

Dependencies/integration: same shared scanner infrastructure through `core_text_space`, `core_bfd`, `hist_check_address`, `sym_lookup`, `arc_add`.

Risks/study notes: opcode check is coarse (`insn & CALL`), so validity relies on subsequent symbol/histogram filtering.

## `sources/binutils-gdb/gprof/sym_ids.c`
Purpose: parses symbol-selection specs from CLI options and materializes inclusion/exclusion symbol tables and arc filters.

Important symbols: `sym_id_add`, `sym_id_parse`, `sym_id_arc_is_present`, internal `struct sym_id` and `struct match`, global `syms[NUM_TABLES]`, plus parsing helpers for `FILENAME:(FUNC|LINE)` and `SPEC/SPEC` arc syntax. Matching can target file, line, or symbol name, stripping the target ABI’s leading symbol prefix during comparison.

Dependencies/integration: depends on the finalized main symbol table, `source_file_lookup_name`, `arc_add`, `arc_lookup`, and `core_bfd`. It populates tables later used by histogram/call-graph filtering.

Risks/study notes: matching is exact-string, not pattern-based. Arc-id tables are built in two passes and can expand large if the user specifies broad selectors. Nonexistent files are represented by a sentinel `Source_File`.

## `sources/binutils-gdb/gprof/sym_ids.h`
Purpose: declares symbol/arc filter table IDs and APIs.

Important symbols: `Table_Id` enum for include/exclude tables across graph/flat/time/annotation/exec output, global `syms`, and parsing/query functions.

Dependencies/integration: shared by `gprof.c`, `hist.c`, and call-graph code.

Risks/study notes: table semantics are positional; callers must use the right enum slot.

## `sources/binutils-gdb/gprof/symtab.c`
Purpose: owns the main symbol table, initializes symbols, sorts/deduplicates entries, and provides address lookup.

Important symbols: `get_symtab_direct`, lazy `get_symtab`, `set_symtab`, `sym_init`, `symtab_finalize`, `sym_lookup`; `cmp_addr` orders by address, then prefers function symbols over non-functions and globals over statics.

Dependencies/integration: depends on `core_text_sect` size for trailing `end_addr`, and on `symtab_init` supplied by `gprof.c`. Every analysis stage uses its lookup/deduplication guarantees.

Risks/study notes: duplicate elimination encodes policy, not just normalization; it can change which symbol survives when aliases share an address. `sym_lookup` assumes sorted contiguous ranges and returns `0` for gaps between adjacent symbols.

## `sources/binutils-gdb/gprof/symtab.h`
Purpose: defines the core symbol-table model used across profiling, output, and filtering.

Important symbols: `Sym` with address range, source mapping, per-basic-block counts, histogram stats, call-graph state, and linkage fields; `Sym_Table`; lookup/finalize/init APIs.

Dependencies/integration: central ABI between `corefile`, histogram code, call-graph code, symbol-ID filters, and output.

Risks/study notes: `Sym` is a broad shared struct with many mutable fields; callers rely on convention about which subfields are valid at each stage.

## `sources/binutils-gdb/gprof/testsuite/Makefile.am`
Purpose: automake source for the `gprof` testsuite.

Important configuration: builds `tst-gmon` with `-O2 -fno-omit-frame-pointer -pg -g`; `NATIVE` gates all tests; creates a stripped-plus-separate-debug-info copy (`tst-gmon2` + `tst-gmon2.debug`) to validate debuglink handling. `.NOTPARALLEL` is explicit because tests share `gmon.out`.

Dependencies/integration: runs shell tests against the built `../gprof$(EXEEXT)`.

Risks/study notes: tests are tightly coupled to profiling instrumentation and exact call-graph expectations, so compiler or architecture changes can perturb them.

## `sources/binutils-gdb/gprof/testsuite/Makefile.in`
Purpose: generated automake output for the testsuite.

Important configuration: expands `NATIVE` conditionals, embeds autotools/test-driver plumbing, and preserves the same build/test recipes from `Makefile.am`.

Dependencies/integration: consumed by configured builds, not authored manually.

Risks/study notes: generated file is large and mostly derivative; meaningful behavior changes should be traced back to `Makefile.am` or `configure.ac`.

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l.sh`
Purpose: validates line-granularity execution counts from `gprof -l -C`.

Important behavior: runs the instrumented binary to create `gmon.out`, extracts `executions` lines with `awk`, sorts them, and compares against expected `(line, function, count)` tuples; accepts either normal or PowerPC function-descriptor names (`f1` vs `.f1`).

Dependencies/integration: exercises runtime profiling plus `gprof` line-symbol lookup.

Risks/study notes: text parsing is output-format-sensitive; changes in user-visible formatting will break the test even if semantics are unchanged.

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof-l2.sh`
Purpose: same validation as `tst-gmon-gprof-l.sh`, but against the stripped binary with separated debug info.

Important behavior: confirms `gprof` still resolves line/function counts after debug info is moved out and linked back with `gnu_debuglink`.

Dependencies/integration: specifically covers `corefile.c` separated-debug-file support.

Risks/study notes: test only covers debuglink-based separation as built in `Makefile.am`; it does not independently validate altlink/build-id fallback paths.

## `sources/binutils-gdb/gprof/testsuite/tst-gmon-gprof.sh`
Purpose: validates plain execution-count output from `gprof -C`.

Important behavior: runs the program, parses `executions` lines into `(function, count)`, sorts, and compares against expected call counts; includes PowerPC dot-name fallback.

Dependencies/integration: basic end-to-end smoke test for `gprof` call counting.

Risks/study notes: same output-format fragility as the line-granularity tests.

## `sources/binutils-gdb/gprof/testsuite/tst-gmon.c`
Purpose: minimal deterministic profiled program used by tests.

Important symbols: weak functions `f1`, `f2`, `f3`; `f2` calls `f1` and blocks tail-call optimization with empty asm; `f3(1000)` calls `f1` and `f2` in a loop; `main` lives in `.text.main` to exercise non-default text-section placement.

Dependencies/integration: built with `-pg -g -fno-omit-frame-pointer` to generate predictable `gmon.out` and line info.

Risks/study notes: expected counts rely on optimizer behavior staying within documented constraints.

## `sources/binutils-gdb/gprof/utils.c`
Purpose: common symbol-name printing helpers for reports.

Important symbols: `print_name_only` optionally demangles via `bfd_demangle`, appends file/line/address context depending on `line_granularity`, `inline_file_names`, and `print_path`; `print_name` adds cycle/index decorations.

Dependencies/integration: uses global output flags and `core_bfd`; consumed by flat-profile and likely call-graph printers.

Risks/study notes: output is presentation-stable enough to affect tests/tools that scrape `gprof` output.

## `sources/binutils-gdb/gprof/utils.h`
Purpose: declares output helper functions.

Important symbols: `print_name_only`, `print_name`.

Dependencies/integration: lightweight shared header for report modules.

Risks/study notes: none beyond coupling output formatting across modules.

## `sources/binutils-gdb/gprof/vax.c`
Purpose: VAX static call scanner, including direct and indirect call detection.

Important symbols: opcode/mode decoding helpers (`vax_operandmode`, `vax_operandlength`, `vax_offset`) and `vax_find_call`, which parses `calls` instructions, resolves relative destinations, and maps indirect calls to a synthetic child symbol.

Dependencies/integration: deeper instruction decoding than other arch files; still feeds the same `arc_add`/`sym_lookup`/`hist_check_address` pipeline.

Risks/study notes: instruction parsing is byte-accurate and easy to get wrong; the code defensively treats many cases as “botched” and falls back to advancing by one byte.

## `sources/binutils-gdb/gprofng/Makefile.am`
Purpose: top-level automake file for the newer `gprofng` subtree.

Important configuration: conditionally includes `libcollector`, `src`, `gp-display-html`, and docs; sets up DejaGNU-based `check-small`, `check-extra`, `check-install`; exports `jdk_inc`, pthread/link flags, and `GPROFNG_*` settings through `AM_MAKEFLAGS`.

Dependencies/integration: separate build/test system from classic `gprof`, but still tied to binutils top-level config and `bfd/development.sh` for `development.exp`.

Risks/study notes: test execution depends on `runtest`/Tcl availability (`TCL_TRY`) and external Java/toolchain settings.

## `sources/binutils-gdb/gprofng/Makefile.in`
Purpose: generated automake output for `gprofng`.

Important configuration: expands recursive subdir traversal, config-header generation, DejaGNU site setup, dist targets, and conditional test commands from `Makefile.am`.

Dependencies/integration: configured-build artifact, not hand-maintained source of truth.

Risks/study notes: like the `gprof` testsuite `Makefile.in`, meaningful changes should be traced back to `Makefile.am`/`configure` inputs.

## `sources/binutils-gdb/gprofng/acinclude.m4`
Purpose: local M4 include aggregator for `gprofng` configure-time macros.

Important configuration: pulls in shared warning/enable/pthread macros plus `config/bison.m4`.

Dependencies/integration: read by aclocal/autoconf to assemble `gprofng`’s configure logic.

Risks/study notes: this is build-system glue only; version skew in referenced macros would affect configure behavior, not runtime code.
