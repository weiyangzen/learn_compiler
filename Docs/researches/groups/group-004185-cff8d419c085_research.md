## `sources/bpf-next/scripts/dtc/libfdt/fdt_sw.c`
- Purpose: implements libfdt’s sequential-write builder for creating a DTB from scratch, with explicit phases for reserve map, structure block, and finalization.
- Important symbols/configuration: `fdt_sw_probe_*()` enforce creation-state transitions; `sw_flags()` reuses `last_comp_version` as temporary creation flags storage; `fdt_grab_space_()` grows the struct block with overflow/space checks; `FDT_CREATE_FLAG_NO_NAME_DEDUP` changes property-name string-table handling.
- Dependencies: relies on `libfdt.h` public ABI, `libfdt_internal.h` helpers like `fdt_offset_ptr_w_()` and `fdt_find_string_()`, and endian helpers from `libfdt_env.h`.
- Integration role: backs public APIs such as `fdt_create*()`, `fdt_begin_node()`, `fdt_property*()`, and `fdt_finish()`, producing a normal `FDT_MAGIC` blob at the end by relocating the temporary reverse-grown string table and fixing `nameoff` values.
- Risks and study notes: intermediate state is encoded in header fields, so partially built blobs are intentionally nonstandard; `fdt_add_string_()` returns negative offsets into the reverse-built string table, which `fdt_finish()` later converts; rollback for failed property allocation only removes the most recent string and assumes append-only string growth.

## `sources/bpf-next/scripts/dtc/libfdt/fdt_wip.c`
- Purpose: provides write-in-place DTB mutation helpers that do not resize or repack the blob.
- Important symbols/configuration: `fdt_setprop_inplace_namelen_partial()` updates a byte range inside an existing property; `fdt_setprop_inplace()` requires exact existing length match; `fdt_nop_region_()` overwrites words with `FDT_NOP`; `fdt_nop_property()` and `fdt_nop_node()` logically remove content without shifting later offsets.
- Dependencies: uses public property lookup routines from libfdt (`fdt_getprop*()`, `fdt_get_property_w()`, `fdt_next_node()`) and endian helpers for `FDT_NOP`.
- Integration role: supports callers that need safe in-place edits for fixed-size values or tombstoning content while preserving surrounding layout and offsets.
- Risks and study notes: partial update bounds check is `proplen < len + idx`; NOPing preserves dead space rather than reclaiming it, so follow-on tools must tolerate holes; subtree removal depends on `fdt_node_end_offset_()` walking structure tags correctly.

## `sources/bpf-next/scripts/dtc/libfdt/libfdt.h`
- Purpose: main public libfdt API/ABI header, defining error codes, version constants, inline endian-safe accessors, iteration macros, and function declarations for read-only, write-in-place, sequential-write, and read-write DTB operations.
- Important symbols/configuration: error namespace `FDT_ERR_*`; version constants `FDT_FIRST_SUPPORTED_VERSION`, `FDT_LAST_COMPATIBLE_VERSION`, `FDT_LAST_SUPPORTED_VERSION`; header access macros like `fdt_totalsize()` and setters like `fdt_set_totalsize()`; convenience wrappers/macros for typed property operations.
- Dependencies: includes `libfdt_env.h` for typed endian storage and `fdt.h` for on-disk structures/tags/constants.
- Integration role: stable boundary consumed by dtc tools and any external code manipulating flattened device trees; many `.c` files in `libfdt/` are implementations of declarations here.
- Risks and study notes: many APIs explicitly permit offset-changing mutations, so callers must not cache node/property offsets across mutating calls; `SWIG` guards show the header is also used for language bindings; helper inlines assume exact property sizes for typed setters.

## `sources/bpf-next/scripts/dtc/libfdt/libfdt_env.h`
- Purpose: environment abstraction layer for libfdt types and endian conversions.
- Important symbols/configuration: defines `fdt16_t`, `fdt32_t`, `fdt64_t` as bitwise-annotated integer types; `FDT_FORCE`/`FDT_BITWISE` support sparse/checker analysis; `cpu_to_fdt*()` and `fdt*_to_cpu()` use byte extraction macros rather than platform intrinsics.
- Dependencies: standard integer/string headers only.
- Integration role: gives libfdt a portable, self-contained endian model for serialized DTB fields and property cells.
- Risks and study notes: conversions are implemented via byte-wise macros, so behavior depends on the object representation of the host integer; this layer intentionally avoids assuming aligned loads/stores.

## `sources/bpf-next/scripts/dtc/libfdt/libfdt_internal.h`
- Purpose: internal-only helpers, alignment macros, pointer math, reserve-map accessors, and validation-assumption controls shared across libfdt implementation files.
- Important symbols/configuration: `FDT_ALIGN`, `FDT_TAGALIGN`; `FDT_RO_PROBE` macro for early blob validation; `FDT_SW_MAGIC` marks sequential-write intermediate blobs; `ASSUME_*` enum and `can_assume()` gate safety/performance tradeoffs via `FDT_ASSUME_MASK`.
- Dependencies: includes `fdt.h` and expects public header macros like `fdt_off_dt_struct()`.
- Integration role: centralizes implementation details not intended for ABI exposure, especially “trust level” configuration that strips checks in constrained builds.
- Risks and study notes: assumption flags materially change safety guarantees; `ASSUME_PERFECT` explicitly tolerates malformed blobs and partial rollback failures, so behavior under adversarial input is intentionally weakened.

## `sources/bpf-next/scripts/dtc/livetree.c`
- Purpose: builds and mutates dtc’s in-memory parse tree (`struct node`, `struct property`, `struct reserve_info`, `struct dt_info`) before serialization or further transformations.
- Important symbols/configuration: constructors like `build_property()`, `build_node()`, `build_dt_info()`; merge logic in `merge_nodes()` for overlays/overrides; reference resolution helpers `get_node_by_path()`, `get_node_by_label()`, `get_node_by_ref()`; phandle assignment via `get_node_phandle()`; generated metadata trees `generate_label_tree()`, `generate_fixups_tree()`, `generate_local_fixups_tree()`.
- Dependencies: depends on `dtc.h` types/macros and `srcpos` ownership helpers; uses libfdt endian helpers for phandle/property cells.
- Integration role: core semantic model between parsing and emission. It handles delete markers, label propagation, overlay orphan fragments, phandle generation, and tree sorting before output.
- Risks and study notes: many operations mark nodes/properties deleted instead of freeing recursively, so traversals must choose `for_each_*` vs `for_each_*_withdel` carefully; `get_node_phandle()` uses a static local counter, which is simple but stateful; merge semantics replace colliding properties wholesale except labels/source positions.

## `sources/bpf-next/scripts/dtc/srcpos.c`
- Purpose: tracks source file stack, include search paths, dependency output, and token/node source coordinates for parser diagnostics.
- Important symbols/configuration: `search_path_head/tail`; recursion guard `MAX_SRCFILE_DEPTH`; `srcfile_push()/pop()` manage include stack; `srcpos_update()` advances line/column counters from consumed text; `srcpos_string*()` format locations; `srcpos_set_line()` handles cpp-style line remapping.
- Dependencies: `dtc.h`, `srcpos.h`, stdio, and utility allocation/path helpers from `util.h`.
- Integration role: parser and pretty-printer annotation infrastructure. It also feeds dependency-file generation through `depfile` and escaped path emission.
- Risks and study notes: `srcfile_pop()` intentionally leaks `srcfile_state` because locations may still reference it; `shorten_to_initial_path()` computes relative-like display strings based on the first input path; include resolution searches current source directory first, then explicit search paths.

## `sources/bpf-next/scripts/dtc/srcpos.h`
- Purpose: public interface for source-position tracking used by the lexer/parser and diagnostic code.
- Important symbols/configuration: `struct srcfile_state`, `struct srcpos`, `YYLTYPE` alias, and the `YYLLOC_DEFAULT` macro that wires bison location aggregation into dtc’s source-position model.
- Dependencies: includes `util.h` and stdio/bool types.
- Integration role: shared contract between parser-generated code, `srcpos.c`, and other modules that attach or print source spans.
- Risks and study notes: `srcpos_extend()` links positions into chains, so callers need to respect ownership and free only via `srcpos_free()`; `YYLLOC_DEFAULT` stores `file` from the last RHS symbol on reductions.

## `sources/bpf-next/scripts/dtc/treesource.c`
- Purpose: parses DTS input into `dt_info` and serializes an in-memory tree back to DTS source text.
- Important symbols/configuration: `dt_from_source()` drives `yyparse()` after pushing the initial source file; `write_propval_*()` render strings and integer arrays with escaping and width-aware formatting; marker logic in `guess_type_markers()` and `add_phandle_marker()` reconstructs typed/property reference syntax.
- Dependencies: parser globals `yyin`, `yyparse`, `yylloc`; tree/query helpers from `dtc.h`; source-location formatting from `srcpos.h`.
- Integration role: bridge between textual DTS and internal tree form, including pretty-printing annotations and symbolic phandle reconstruction for round-tripping.
- Risks and study notes: type reconstruction is heuristic when markers are absent, preferring printable strings then 32-bit cells; output fidelity depends on marker metadata, so unmarked binary data may round-trip with a different textual style.

## `sources/bpf-next/scripts/dtc/update-dtc-source.sh`
- Purpose: maintenance script to import an updated upstream dtc/libfdt snapshot into the kernel `scripts/dtc` subtree and create a commit.
- Important symbols/configuration: `DTC_SOURCE`, `LIBFDT_SOURCE`, `FDTOVERLAY_SOURCE` define the import set; `get_last_dtc_version()` scrapes prior import commits; post-copy `sed` rewrites `libfdt.h` includes from angle-bracket to local form.
- Dependencies: assumes neighboring `dtc` git checkout, `make check`, `git`, `sed`, and shell utilities.
- Integration role: preserves the vendored dtc mirror inside the kernel tree rather than building directly from upstream sources.
- Risks and study notes: the script admits it is only partially robust; it assumes import history format, shared directory layout, and GNU `sed -i --`; it stages and commits directly, so it is operational tooling rather than a library.

## `sources/bpf-next/scripts/dtc/util.c`
- Purpose: common utility implementation for dtc command-line tools and libfdt-based file I/O helpers.
- Important symbols/configuration: allocation/string helpers `xstrdup`, `xasprintf*`, `join_path`; encoding helpers `get_escape_char()`, `util_is_printable_string()`; DTB file I/O `utilfdt_read*()` and `utilfdt_write*()`; formatting helpers `utilfdt_decode_type()`, `utilfdt_print_data()`, `util_usage()`, `util_version()`.
- Dependencies: standard C/POSIX APIs plus `libfdt.h`, `util.h`, and generated `version_gen.h`.
- Integration role: shared runtime support across dtc frontends, especially file reading/writing and consistent CLI help/version output.
- Risks and study notes: `utilfdt_read_err()` returns `*len = bufsize`, not the final byte count `offset`, which matters when callers interpret length as bytes read; `utilfdt_write_err()` uses `fdt_totalsize(blob)`, so it assumes the blob header is valid before writing.

## `sources/bpf-next/scripts/dtc/util.h`
- Purpose: shared utility declarations/macros for dtc tools.
- Important symbols/configuration: GCC format/noreturn attributes, `die()`, `xmalloc()/xrealloc()`, `usage()`/`util_getopt_long()` helpers, and common option macro sets for consistent CLI behavior.
- Dependencies: stdlib/stdarg/stdbool/getopt.
- Integration role: lightweight support layer used pervasively by dtc sources for allocation, fatal errors, and option parsing.
- Risks and study notes: `die()` exits immediately and writes a fixed `FATAL ERROR:` prefix; allocation wrappers hard-fail instead of propagating errors, which simplifies callers but narrows recovery paths.

## `sources/bpf-next/scripts/dtc/version_gen.h`
- Purpose: generated version stamp used by dtc utilities.
- Important symbols/configuration: `#define DTC_VERSION "DTC 1.7.2-g53373d13"`.
- Dependencies: consumed by `util.c`.
- Integration role: feeds `util_version()` output and likely packaging/diagnostic paths.
- Risks and study notes: generated content is build/import metadata, so drift between source snapshot and this string would confuse user-visible version reporting.

## `sources/bpf-next/scripts/dtc/yamltree.c`
- Purpose: emits the in-memory device tree as YAML using libyaml events.
- Important symbols/configuration: `yaml_error_name[]` for diagnostics; `yaml_emitter_emit_or_die` wrapper; `yaml_propval_int()` tags integer sequences as `!u8/!u16/!u32/!u64` and individual phandle cells as `!phandle`; `dt_to_yaml()` emits a single-document sequence containing the root mapping.
- Dependencies: `yaml.h`, dtc tree structures, source-position include only for shared headers.
- Integration role: alternate serializer beside DTS output, preserving typed markers enough to represent DT property structure in YAML form.
- Risks and study notes: code assumes markers already exist and dies if a nonempty property lacks them; string output asserts 7-bit ASCII; deleted nodes are skipped entirely.

## `sources/bpf-next/scripts/dummy-tools/dummy-plugin-dir/include/plugin-version.h`
- Purpose: placeholder file to satisfy build/probe logic expecting a GCC plugin include tree.
- Important symbols/configuration: none; file is empty.
- Dependencies: referenced indirectly by build checks such as `test -e .../include/plugin-version.h`.
- Integration role: likely supports test or dummy-tool environments where only path existence matters.
- Risks and study notes: because it is empty, it can only satisfy existence checks, not consumers expecting actual plugin version macros.

## `sources/bpf-next/scripts/elf-parse.c`
- Purpose: maps an ELF file, inspects its class/endianness/type, and initializes a global dispatch table for class- and endian-correct field access.
- Important symbols/configuration: `map_file()` uses `mmap(PROT_READ|PROT_WRITE, MAP_SHARED)` on regular files; `elf_parse()` validates `ELFMAG`, `EI_VERSION`, type bitmask, and selects 32/64-bit accessor functions into global `elf_parser`; `elf_map_machine()` and `elf_map_long_size()` expose common queried attributes.
- Dependencies: POSIX file/mmap/stat APIs and accessor definitions from `elf-parse.h`.
- Integration role: common ELF backend for scripts/tools that need to rewrite relocation/addend data or inspect sections without duplicating 32/64-bit and endian branching.
- Risks and study notes: `elf_parser` is global mutable state, so concurrent parsing of mixed ELF formats would be unsafe; files are opened read-write and mmapped shared, which is stronger than pure inspection requires.

## `sources/bpf-next/scripts/elf-parse.h`
- Purpose: declares the ELF parsing abstraction and supplies inline accessor helpers for 32-bit/64-bit ELF structures across both endiannesses.
- Important symbols/configuration: union wrappers `Elf_Ehdr`, `Elf_Shdr`, `Elf_Sym`, `Elf_Rela`; `struct elf_funcs` dispatch table; macro-generated accessors for ELF headers/sections/symbols/relocations; endian read/write helpers using `tools/be_byteshift.h` and `tools/le_byteshift.h`.
- Dependencies: system `<elf.h>` plus kernel tools byte-shift helpers.
- Integration role: isolates higher-level code from direct `Elf32_*` vs `Elf64_*` branching and raw unaligned-endian handling.
- Risks and study notes: there are duplicate `SHDR_WORD` macro definitions in the header; function-pointer dispatch depends on prior `elf_map()`/`elf_parse()` initialization of the global `elf_parser`.

## `sources/bpf-next/scripts/extract-module-sig.pl`
- Purpose: extracts a Linux kernel module’s appended signature metadata or payload from the trailer format.
- Important symbols/configuration: fixed magic string `"~Module signature appended~\n"`; 12-byte descriptor unpacked as `CCCCCxxxN` into algorithm/hash/id-type/name/kid/sig lengths; CLI parts `-0`, `-a`, `-d`, `-n`, `-k`, `-s`.
- Dependencies: core Perl I/O and binary string operations only.
- Integration role: inspection/forensics helper for signed modules, useful in build, packaging, or debugging workflows.
- Risks and study notes: the script trusts trailer offsets after basic size checks; diagnostics go to stderr while binary outputs go to stdout; `id_type` handling is informational and does not validate cryptographic semantics.

## `sources/bpf-next/scripts/extract-sys-certs.pl`
- Purpose: extracts the built-in system certificate blob from a `vmlinux` image by combining section-table and symbol information.
- Important symbols/configuration: parses `objdump -h` for section ranges, `nm` or optional `System.map` for `__cert_list_start` and `system_certificate_list_size`, then reads raw bytes from the containing section and writes them to the target keyring file.
- Dependencies: Perl, `Math::BigInt`, `objdump`, `nm`, and filesystem seek/read/write support.
- Integration role: offline extraction tool for kernel embedded cert lists, especially when raw symbol/file offsets need to be correlated manually.
- Risks and study notes: heavily depends on external tool output formats; size is read as `unpack 'L!'`, which is native-endian/platform-sized Perl interpretation rather than an explicitly fixed-endian ELF field decode.

## `sources/bpf-next/scripts/extract_xc3028.pl`
- Purpose: firmware extraction/repack script that slices vendor Windows driver binaries into Linux firmware blobs for xc3028/xc2028 tuners.
- Important symbols/configuration: verifies source files with hardcoded MD5s; low-level helpers `get_hunk()`, `write_le16/32/64()`, `write_hunk_fix_endian()`; two large builders `main_firmware_24()` and `main_firmware_27()` emit descriptor tables and payload hunks at hardcoded offsets.
- Dependencies: Perl I/O, `md5sum` command, and specific upstream driver files (`UDXTTM6000.sys`, `hcw85bda.sys`).
- Integration role: conversion tooling from proprietary distribution format to kernel firmware format, not part of runtime kernel behavior.
- Risks and study notes: almost entirely table-driven with magic offsets/sizes, so any source driver variation breaks extraction; `use strict` is commented out; endian-fix logic walks length-prefixed records and assumes the vendor blob layout exactly matches expectations.

## `sources/bpf-next/scripts/file-size.sh`
- Purpose: prints the size of a file in bytes.
- Important symbols/configuration: `set -- $(ls -dn "$1")` and `printf '%s\n' "$5"` extract the size column from `ls -dn`.
- Dependencies: POSIX shell plus `ls`.
- Integration role: tiny helper script for build or tooling pipelines that want a shell-level file-size query.
- Risks and study notes: parsing `ls` output is locale/format fragile compared with `stat`; behavior depends on the exact field ordering of `ls -dn`.

## `sources/bpf-next/scripts/gcc-plugins/Kconfig`
- Purpose: Kconfig entry point for enabling GCC plugin support in kernel builds.
- Important symbols/configuration: `HAVE_GCC_PLUGINS` is arch-selected; `GCC_PLUGINS` depends on GCC and existence of `plugin-version.h` in the compiler plugin include dir; `GCC_PLUGIN_LATENT_ENTROPY` exposes one concrete plugin option.
- Dependencies: Kbuild `success`/`shell` functions and compiler layout conventions.
- Integration role: policy/configuration gate that decides whether the build system should compile and load GCC plugins.
- Risks and study notes: availability test is path-existence based, so a dummy or incomplete plugin include tree can satisfy it; only visible plugin option here is latent entropy, but `Makefile` is generic for more plugins.

## `sources/bpf-next/scripts/gcc-plugins/Makefile`
- Purpose: generic Kbuild logic for compiling GCC plugins as host-side shared objects and generating related headers.
- Important symbols/configuration: `randomize_layout_seed.h` is generated from `randstruct.seed`; `plugin_cxxflags` inject compiler-version include, plugin include path, PIC/no-rtti/no-exceptions, and dependency generation; `plugin-single`, `plugin-multi`, and `plugin-objs` derive build rules from `$(GCC_PLUGIN)` and optional `*-objs` lists.
- Dependencies: GCC plugin headers from `$(CC) -print-file-name=plugin`, host C++ compiler/linker, and standard Kbuild helper macros like `if_changed_dep`.
- Integration role: build backend for all GCC plugins, ending with a touched `include/generated/gcc-plugins.h` marker when plugin artifacts exist.
- Risks and study notes: assumes GCC-compatible plugin ABI and C++ build environment; seed generation embeds a private randomization secret into a header, so artifact handling matters; plugin composition is dynamic from make variables rather than explicit targets.
