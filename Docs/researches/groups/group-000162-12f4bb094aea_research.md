## `sources/binutils-gdb/binutils/rename.c`
- Purpose: fallback “smart rename” for binutils outputs that actually copies bytes into an existing destination path, preserves the destination symlink object by writing through it, optionally restores timestamps, then unlinks the source.
- Important symbols: `COPY_BUF`, `simple_copy()`, nanosecond `stat` helpers copied from gnulib, `set_times()`, `smart_rename()`.
- Dependencies: POSIX file APIs (`open/read/write/lseek/unlink`), optional `utimensat`/`utimes`/`utime`, and binutils diagnostics via `non_fatal()`/`_()`.
- Integration role: utility layer for tools that need atomic-ish output replacement while keeping target symlink semantics and some metadata.
- Risks and study notes: `smart_rename()` unlinks `from` even when `simple_copy()` fails; `preserve_dates` assumes `target_stat` is usable and passes it to `set_times()` without a null guard; `simple_copy()` opens `to` without `O_CREAT`, so callers must provide an already-existing target path.

## `sources/binutils-gdb/binutils/resbin.c`
- Purpose: central codec between raw Windows resource binary blobs and `windres`’ internal `rc_res_resource` graph, in both directions.
- Important symbols: top-level dispatchers `bin_to_res()` and `res_to_bin()`, shared string/id helpers `get_unicode()`, `get_resid()`, version helper `get_version_header()`, plus per-type parsers/serializers for menus, dialogs, string tables, version info, toolbar, cursor/icon groups, rcdata, and generic blobs.
- Dependencies: `windres.h` resource model, endian-aware `windres_get_*`/`windres_put_*`, allocation helpers `res_alloc()`/`reswr_alloc()`, and `set_windres_bfd_content()`.
- Integration role: shared serialization layer used by `.res` IO (`resres.c`), PE/COFF `.rsrc` IO (`rescoff.c`), and RC text handling indirectly through the common resource structures.
- Risks and study notes: many parsed resources keep pointers into the original input buffer rather than deep-copying payloads, so lifetime of the source blob matters; parsing is defensive in many places, with explicit fuzz-hardening for `MENUEX` length rounding; toolbar list construction is O(n²); version parsing is strict about fixed signatures/layout and assumes ASCII keys encoded as UTF-16.

## `sources/binutils-gdb/binutils/rescoff.c`
- Purpose: read and write Windows resources embedded in PE/COFF `.rsrc` sections.
- Important symbols: `read_coff_rsrc()`, recursive `read_coff_res_dir()`, `read_coff_data_entry()`, size prepass `coff_bin_sizes()`, directory/data builders `coff_to_bin()` and `coff_res_to_bin()`, plus `struct coff_write_info` for staged section layout.
- Dependencies: BFD/PE internals (`obj_pe`, `pe_data(...)->pe_opthdr.ImageBase`, section symbols, relocations), `windres` resource structs, and the binary codec in `resbin.c`.
- Integration role: backend that maps the internal resource tree to the PE resource directory format, string table area, resource data entries, actual resource blobs, and RVA relocations.
- Risks and study notes: write path is architecture-biased by compile-time `DLLTOOL_*` selection and otherwise falls back to an explicitly i386-specific default; RVA relocation handling is called out as target-sensitive; read path intentionally limits nesting depth to avoid malformed-resource recursion; resource objects again reference the loaded `.rsrc` buffer.

## `sources/binutils-gdb/binutils/resrc.c`
- Purpose: RC-text frontend/backend for `windres`: preprocess and parse `.rc` files into internal resources, and pretty-print internal resources back to RC syntax.
- Important symbols: preprocessing/input pipeline `run_cmd()`, `open_input_stream()`, `look_for_default()`, `read_rc_file()`, parser hooks `yyerror()`/`rcparse_warning()`, large `define_*` family for resource construction, `rcdata_render_as_buffer()`/`rcdata_copy()`, and RC emitters `write_rc_directory()`/`write_rc_resource()` plus per-type writers.
- Dependencies: external parser/lexer (`yyparse`, `rcparse_*`), search/path helpers like `open_file_search()` and `windres_add_include_dir()`, `windres.h` resource constructors, safe ctype, `pexecute`/`pwait` or `popen`.
- Integration role: user-facing resource format bridge; also handles file-based imports for icons, cursors, bitmaps, fonts, message tables, and converts those formats into the shared internal resource tree.
- Risks and study notes: heavily global-state-driven (`resources`, `rc_filename`, counters, pipes), so not reentrant; command splitting in `run_cmd()` is simplistic; several visible bugs stand out: `define_group_cursor_rcdata()` creates the resource under `RT_GROUP_ICON` instead of `RT_GROUP_CURSOR`, `define_cursor_rcdata()` uses `data + BIN_CURSOR_SIZE` instead of `pb_data + BIN_CURSOR_SIZE`, and `define_fontdir_rcdata()` does byte-offset math through a typed pointer; writer side emits comments for metadata RC syntax cannot faithfully encode.

## `sources/binutils-gdb/binutils/resres.c`
- Purpose: read and write Win32 binary `.res` files using the shared `windres` resource model.
- Important symbols: `read_res_file()`, `write_res_file()`, recursive `write_res_directory()`, `write_res_resource()`, `write_res_bin()`, header/id helpers `write_res_header()`/`write_res_id()`/`write_res_info()`, readers `read_res_data_hdr()`/`read_res_id()`/`read_unistring()`, and format probes `probe_binary()`/`skip_null_resource()`.
- Dependencies: BFD opened as binary via `windres_open_as_binary()`, common resource codec in `resbin.c`, endian helpers in `windres_bfd`, and directory insertion helpers reimplemented locally in `res_add_resource()`/`res_append_resource()`.
- Integration role: `.res` backend parallel to `rescoff.c`, used when `windres` is converting to or from standalone resource-object files instead of PE sections or RC text.
- Risks and study notes: file-level FIXME says cross builds are incorrect because `.res` handling still assumes host-compatible integer layout/swapping; parser and writer use global static `resources`/`filename`; endianness is guessed from the null-resource header and flipped if probing fails; resource payloads are read into buffers that parsed objects may reference directly.

## `sources/binutils-gdb/binutils/sanity.sh`
- Purpose: shell smoke test for a built binutils directory, exercising `size`, `objdump`, `nm`, `strip`, and `ranlib`/`ar` binaries against the tool binaries themselves.
- Important symbols/configuration: first argument selects `BIN`, `set -e` forces early exit, temporary workspace `TMPDIR=./binutils-$$`.
- Dependencies: standard POSIX shell utilities plus the built binutils executables in the chosen directory.
- Integration role: lightweight post-build sanity check rather than a formal test harness; validates that core tools at least start, inspect binaries, and strip copies without crashing.
- Risks and study notes: variables are largely unquoted, temp dir naming is predictable, cleanup is not trap-protected, and the script has no semantic assertions beyond exit status; `ar`/`ranlib` sections are placeholders with no dedicated coverage.

## `sources/binutils-gdb/binutils/size.c`
- Purpose: implementation of the `size` CLI, reporting section sizes in Berkeley, GNU, or SysV formats for objects, archives, and core files via BFD.
- Important symbols: option state (`radix`, `selected_output_format`, `show_totals`, `show_common`, `target`), `display_file()`/`display_archive()`/`display_bfd()`, `calculate_common_size()`, `print_berkeley_or_gnu_format()`, `print_sysv_format()`, and section walkers `berkeley_or_gnu_sum()`/`sysv_internal_*()`.
- Dependencies: BFD for file/archive/core handling and section/symbol traversal, libiberty `expandargv()`, getopt long options, and common binutils messaging/version helpers.
- Integration role: standalone reporting tool layered over BFD, with logic for archive member traversal and optional `*COM*` symbol-size aggregation.
- Risks and study notes: many printed totals cast `bfd_size_type` down to `unsigned long`, which can truncate on very large objects; output logic is global-state-based and not reusable; empty/nonexistent files only flip `return_code` without much detail; “Berkeley” is consistently misspelled as `BERKLEY` in enum constants but internally harmless.

## `sources/binutils-gdb/binutils/srconv.c`
- Purpose: convert COFF object files into Hitachi Sysroff OM/LM format while attempting to preserve debug information.
- Important symbols: output pipeline `wr_module()` with `wr_cs()`/`wr_hd()`/`wr_unit_info()`/`wr_object_body()`/`wr_debug()`/`wr_tr()`, record writers like `wr_sc()`/`wr_ob()`/`wr_rl()`, debug tree walkers `walk_tree_symbol()`/`walk_tree_type()`/`walk_tree_scope()`, and `prescan()` for converting commons into section-backed definitions.
- Dependencies: BFD, `coffgrok.h` parsed COFF tree, `sysroff.h`, generated swap helpers from the included `sysroff.c`, `libcoff`, and plain `FILE *` output.
- Integration role: specialized standalone translator, not general binutils infrastructure; it consumes COFF symbol/type/line tables and emits Sysroff records directly.
- Risks and study notes: architecture support is hard-coded to H8/300 variants and SH; many constants are fixed or ancient (`DATE`, register tables, record sizes, 20k-element ID arrays); output generation is manual and fragile, with many `fatal()` paths and minimal validation; `quick` is obsolete, and `prescan()` mutates common symbols unless `-n` is used.
