## `sources/binutils-gdb/binutils/MAINTAINERS`
- Purpose: governance file for Binutils/GDB shared tree maintenance, patch routing, approval policy, copyright handling, and branch procedure; not executable, but it controls how source/build changes are expected to flow.
- Important configuration/policy: blanket write privileges, per-architecture maintainers, special routing for top-level `config.guess`/`config.sub`, libiberty patches via GCC lists, testsuite approval rules, branch naming/tagging conventions, and explicit LLM-generated patch restrictions.
- Integration role: affects contribution workflow for files in this subset, especially build-system files (`Makefile.am`, `aclocal.m4`) and target-specific code ownership.
- Risks/study notes: policy is operationally significant for anyone modifying generated build files or target code; note the split between Binutils-owned configure machinery and GNU config-owned scripts, plus the current prohibition on non-trivial LLM-generated contributions.

## `sources/binutils-gdb/binutils/Makefile.am`
- Purpose: primary Automake source for the `binutils/` directory; defines programs, generated sources, build flags, install behavior, tests, and documentation hooks.
- Important symbols/configuration: `bin_PROGRAMS`, `noinst_PROGRAMS`, `RENAMED_PROGS`, `TOOL_PROGS`, `AM_CPPFLAGS`, `AM_CFLAGS`, `BFDLIB`, `OPCODES`, conditional `LIBCTF`, `LIBSFRAME`, `CC_FOR_TARGET`, `BUILD_*` feature toggles, and generated parser/header lists in `BUILT_SOURCES`.
- Dependencies: heavily tied to `bfd`, `opcodes`, `libctf`, `libsframe`, `libiberty`, gettext, zlib/zstd, debuginfod, msgpack, yacc/lex outputs, and DejaGNU. `readelf` and `objdump` have extra per-tool link flags; `sysinfo`/`bin2c` are built with `CC_FOR_BUILD`.
- Integration role: this file assembles nearly all user-facing binutils binaries (`ar`, `objdump`, `readelf`, `addr2line`, `windres`, etc.), generates parser code, wires tests/docs, and installs compatibility renames and `tooldir` hardlinks.
- Risks/study notes: manual custom rules override Automake defaults for warning suppression and extra compile flags; generated-source ordering matters (`sysinfo.h`, parser headers, `sysroff.c`); installation is nontrivial because `nm-new`/`strip-new`/`cxxfilt` are renamed at install time.

## `sources/binutils-gdb/binutils/Makefile.in`
- Purpose: generated Automake output consumed by `configure`/`make`; expands `Makefile.am` into concrete build, install, clean, info/manpage, and dependency-tracking rules.
- Important symbols/configuration: substituted `@...@` variables from `configure`, explicit object graphs for each tool, `man_MANS` generation from `doc/binutils.texi`, recursive targets, `site.exp` generation for DejaGNU, and concrete install/uninstall logic for renamed programs and docs.
- Dependencies: same core libraries as `Makefile.am`, plus generated dependency includes under `$(DEPDIR)`, texinfo/pod tools for docs, and automake support scripts (`ylwrap`, `depcomp`, `missing`, `install-sh`).
- Integration role: the actual file users build from; captures the post-Automake contract, including all custom compile recipes (`objdump`, `dwarf`, `readelf`, parser objects) and documentation/manpage extraction.
- Risks/study notes: generated file should normally not be hand-edited; any direct changes will be overwritten by Automake. It is still useful for studying exact target expansion, install naming, and how maintainer-mode gates regeneration.

## `sources/binutils-gdb/binutils/aclocal.m4`
- Purpose: generated Autoconf macro bundle for this directory; aggregates Automake machinery and includes Binutils/BFD/config `.m4` fragments needed by `configure.ac`.
- Important symbols/configuration: Automake version lock (`1.15.1`), Autoconf version warning (`2.69`), dependency tracking macros, maintainer mode, silent rules, tar creation logic, install-strip behavior, and final `m4_include(...)` list that imports Binutils/BFD/config checks.
- Dependencies: depends on sibling macro files under `../bfd`, `../config`, and libtool `.m4` files; these become prerequisites in `Makefile.in` regeneration.
- Integration role: supports generation of `configure` and indirectly all substituted variables used in `Makefile.in` such as `WARN_CFLAGS`, `DEBUGINFOD_*`, `ZSTD_*`, `BUILD_*`, and feature conditionals.
- Risks/study notes: this is generated infrastructure, not project logic. The most valuable study angle is the included macro set and version coupling; mismatched Autoconf/Automake can subtly perturb generated build files.

## `sources/binutils-gdb/binutils/addr2line.c`
- Purpose: implements the `addr2line` CLI, translating addresses or `symbol+offset` expressions into source file, line, discriminator, and optionally function/inlining information.
- Important symbols/configuration: global option state (`unwind_inlines`, `with_addresses`, `with_functions`, `do_demangle`, `pretty_print`, `base_names`), `demangle_flags`, symbol table cache (`symcount`, `syms`), lookup helpers `slurp_symtab`, `find_address_in_section`, `find_offset_in_section`, `lookup_symbol`, `translate_addresses`, and `process_file`.
- Dependencies: BFD for object/archive parsing and line lookup, ELF backend metadata for sign-extension handling, libiberty demangling/argv expansion/xmalloc, gettext, and `bucomm` helpers such as `set_default_bfd_target`, `print_version`, `list_supported_targets`.
- Integration role: one of the simpler front-end tools built from shared Binutils support; reuses shared localization and target-selection behavior, but most logic is local to translating PCs via `bfd_find_nearest_line_discriminator` and `bfd_find_inliner_info`.
- Risks/study notes: many globals make control flow stateful; `lookup_symbol` is linear over `syms` and demangles repeatedly on fallback; `is_symbol` uses heuristics that can misclassify some hex-like identifiers; ELF sign-extension logic is architecture-sensitive and worth tracing if address interpretation looks wrong.

## `sources/binutils-gdb/binutils/ar.c`
- Purpose: main implementation of `ar` and `ranlib`, covering archive inspection, extraction, modification, symbol-table writing, thin archives, deterministic mode, MRI mode dispatch, and plugin-aware operation.
- Important symbols/configuration: global operation flags (`operation`, `write_armap`, `deterministic`, `postype`, `newer_only`, `make_thin_archive`, `full_pathname`, `ar_truncate`, `counted_name_mode`), option parsing in `decode_options`, archive traversal helpers (`map_over_members`, `get_pos_bfd`), file mutation paths (`delete_members`, `move_members`, `replace_members`, `write_archive`), and `open_inarch`.
- Dependencies: BFD archive API, `arsup` MRI helpers, `binemul` emulation hooks, `plugin.h`, `filenames.h`, `bucomm` utility/error functions, and libc filesystem calls (`stat`, `chmod`, temp files, rename).
- Integration role: central archive tool in the suite, with `ranlib` behavior embedded via `is_ranlib` and `ranlib_main`; delegates target/emulation-specific append/replace semantics to `binemul` and reuses `extract_file` from the same TU for MRI support.
- Risks/study notes: heavy global mutable state and dual-mode `ar`/`ranlib` behavior make reasoning non-local; archive member chains are manipulated directly via `archive_next`, so pointer-order bugs matter; deterministic mode changes semantics of `-u`; extraction path sanitizes member names unless `--output` is used, which is security-relevant.

## `sources/binutils-gdb/binutils/arsup.c`
- Purpose: MRI-compatibility support layer used by the parser/command interpreter behind `ar -M`; provides archive open/save/list/add/delete/replace/extract primitives over a mutable in-memory archive chain.
- Important symbols/configuration: stateful globals `obfd`, `real_name`, `temp_name`, `temp_fd`, `outfile`; dispatcher `map_over_list`; command entry points `ar_open`, `ar_addlib`, `ar_addmod`, `ar_delete`, `ar_replace`, `ar_extract`, `ar_save`, `ar_end`, plus interaction helpers `prompt` and `maybequit`.
- Dependencies: BFD archive APIs, `open_inarch`/`extract_file` from `ar.c`, `filenames.h`, `bucomm`/`libiberty` temp-file and rename helpers, and `struct list` from `arsup.h`.
- Integration role: bridges the MRI parser (`yyparse`) to the same BFD archive-manipulation substrate used by regular `ar`, but keeps its own open-output-archive state and command semantics.
- Risks/study notes: strongly stateful and not reentrant; several paths print errors and continue/exit via `maybequit` rather than structured return values; archive ordering is mostly front-insertion; `ar_open` copies existing archive members into `obfd->archive_head` directly, so ownership/lifetime is subtle.

## `sources/binutils-gdb/binutils/arsup.h`
- Purpose: small interface for MRI `ar` support.
- Important symbols/configuration: `struct list { char *name; struct list *next; }`, command prototypes (`ar_open`, `ar_save`, `ar_replace`, `ar_delete`, `ar_addlib`, `ar_addmod`, `ar_extract`, etc.), parser hooks `yylex`/`yyparse`, `extract_file`, and `interactive`.
- Dependencies: exposes `bfd *` in declarations, so consumers must include BFD headers before or around it.
- Integration role: shared contract between `ar.c`, `arsup.c`, and the generated MRI parser/lexer.
- Risks/study notes: header is intentionally thin and relies on external global state; consumers need to know that many functions operate on implicit `obfd`/interactive state rather than explicit handles.

## `sources/binutils-gdb/binutils/bfdtest1.c`
- Purpose: minimal regression test for BFD archive iteration behavior using filename-based opening.
- Important symbols/configuration: `die`, two scans using `bfd_openr_next_archived_file`, and a count that must return to zero on the second scan.
- Dependencies: only `bfd.h` and core BFD open/check/close/archive iteration APIs.
- Integration role: built as a `noinst_PROGRAMS` test binary from `Makefile.am`; helps validate that iterating archived members and reopening the scan is stable.
- Risks/study notes: very small and intentionally brutal; it checks for the pathological case where `bfd_openr_next_archived_file` returns the same handle twice and for count consistency across rescans.

## `sources/binutils-gdb/binutils/bfdtest2.c`
- Purpose: second BFD regression test, exercising archive opening through custom iovec callbacks instead of standard filename I/O.
- Important symbols/configuration: iovec callbacks `iovec_open`, `iovec_read`, `iovec_stat`; fallback format probe `check_format_any`; main path using `bfd_openr_iovec` then `bfd_openr_next_archived_file`.
- Dependencies: BFD iovec interface, stdio/fseek/fread/fstat, and archive-format probing.
- Integration role: validates that archive access works for nonstandard I/O backends, which matters for embedders or alternate stream sources.
- Risks/study notes: callback set is read-only and omits write/close callbacks; `check_format_any` retries using the first ambiguous target, so it specifically tests BFD’s target-disambiguation path.

## `sources/binutils-gdb/binutils/bin2c.c`
- Purpose: tiny host tool that converts stdin bytes to comma-separated `0xNN` C initializer text, 16 bytes per line.
- Important symbols/configuration: `SET_BINARY(fileno(stdin))` from `binary-io.h`, simple help detection on `-h`/`--h`, and one-byte streaming loop.
- Dependencies: standard I/O plus `binary-io.h` for Windows-safe binary stdin handling.
- Integration role: built with `CC_FOR_BUILD`; used by build-time generation workflows rather than installed end-user tooling.
- Risks/study notes: intentionally simple; it always writes to stdout and accepts no filenames, so callers must manage redirection. The usage check requires exactly `argc == 1`, which is stricter than many Unix filters.

## `sources/binutils-gdb/binutils/binemul.c`
- Purpose: archive-emulation dispatch layer for `ar`, routing append/replace/usage/arg parsing to the selected emulation vector while providing default implementations.
- Important symbols/configuration: external `bin_dummy_emulation`, public wrappers `ar_emul_usage`, `ar_emul_append`, `ar_emul_replace`, `ar_emul_parse_arg`, and defaults `ar_emul_default_*`; core helper `do_ar_emul_append` handles flattening archive members into thin archives.
- Dependencies: `binemul.h`, BFD open/archive iteration APIs, and shared error/reporting macros from the header.
- Integration role: isolates target/emulation-specific behavior from `ar.c`; `Makefile.am` injects `-Dbin_dummy_emulation=$(EMULATION_VECTOR)` so the chosen `emul_*.c` implementation fills this interface.
- Risks/study notes: behavior is highly dependent on the emulation vector not shown here; `flatten` recursion can splice archive members directly into the destination list, so ownership/order assumptions matter.

## `sources/binutils-gdb/binutils/binemul.h`
- Purpose: declaration header for the `ar` emulation interface and common helper macros.
- Important symbols/configuration: function prototypes for append/replace/parse/usage paths, verbose-print macros, `AR_EMUL_ELEMENT_CHECK`, and `bin_emulation_xfer_type` with hooks `ar_usage`, `ar_append`, `ar_replace`, `ar_parse_arg`.
- Dependencies: includes `sysdep.h`, `bfd.h`, and `bucomm.h`; consumers need BFD types and gettext-aware printing.
- Integration role: formal ABI between `ar.c`/`binemul.c` and target-specific emulation vectors such as `emul_$(EMULATION).c`.
- Risks/study notes: interface is intentionally narrow but stateful through passed `bfd **` list pointers; study this alongside `binu emul.c` to understand how archive member insertion order is customized per emulation.
