## `sources/binutils-gdb/bfd/stabs.c`
- Purpose: linker-side support for STABS debug info stored in `.stab`/`.stabstr` sections on COFF/ELF-style objects. It merges string tables, removes duplicate include blocks, discards dead entries, rewrites final sections, and maps old offsets to new ones.
- Important symbols: `STABSIZE`/`STRDXOFF`/... define the on-disk 12-byte STABS record layout; `struct stab_section_info` tracks per-section exclusion decisions, string indices, and skip maps; `struct stab_excl_list` records `N_BINCL` entries later rewritten as `N_EXCL`; `_bfd_link_section_stabs`, `_bfd_discard_section_stabs`, `_bfd_write_section_stabs`, `_bfd_write_stab_strings`, `_bfd_stab_section_offset` are the core phases.
- Dependencies: uses BFD allocators/string tables/hash tables, section flags, endian-aware `bfd_get_32`/`bfd_put_32`, and STABS constants from `aout/stab_gnu.h`. The include de-dup hash is keyed by header filename and validated by aggregate character sums plus full buffered symbol text.
- Integration role: called during linker symbol-add, discard, and final write passes. It shrinks `.stab`, suppresses input `.stabstr` sections, populates one linker-created output `.stabstr`, and provides relocation/offset fixups for consumers that still refer to original STABS offsets.
- Risks: logic is hardwired to 32-bit STABS fields despite the explicit FIXME for 64-bit formats; duplicate-header detection depends on string normalization rules that skip file numbers after `(`; malformed string indexes and unusual relocation patterns abort optimization; `stridxs` uses `-1` as a tombstone in an unsigned-sized field, so callers must preserve that convention.
- Study notes: follow the lifecycle of `stridxs` and `cumulative_skips`; understand that section `rawsize` preserves original record count after `size` shrinks; the type-0 STABS entry is treated specially as per-compilation-unit string-table metadata.

## `sources/binutils-gdb/bfd/syms.c`
- Purpose: generic symbol-table support for BFD plus shared STABS line lookup logic used by COFF/ELF back ends.
- Important symbols: `bfd_set_symtab`, `bfd_is_local_label`, `bfd_print_symbol_vandf`, `_bfd_generic_make_empty_symbol`, `bfd_decode_symclass`, `bfd_symbol_info`, `_bfd_generic_read_minisymbols`, `_bfd_generic_minisymbol_to_symbol`; STABS lookup centers on `struct indexentry`, `struct stab_find_info`, `_bfd_stab_section_find_nearest_line`, and `_bfd_stab_cleanup`.
- Dependencies: dispatches heavily through target vectors (`BFD_SEND` macros documented elsewhere), uses section flag semantics to derive nm-style symbol classes, and uses `aout/stab_gnu.h` constants for source/line recovery. Relocatable `.stab` handling depends on canonicalized relocations and assumes simple 32-bit absolute fixups.
- Integration role: this is common infrastructure every back end can reuse. Back ends provide target-specific symbol readers/writers, but generic helpers supply canonical symbol allocation, mini-symbol fallback, symbol printing/classification, and a reusable STABS nearest-line engine with optional caching.
- Risks: symbol classification is heuristic for COFF special sections and incomplete for all formats; `bfd_symbol_error_name` is a sentinel pointer, so equality checks rely on address identity; STABS parsing mutates cached function-name strings in place by replacing `:` with `\0`; the line-lookup path explicitly notes missing support for split `.stab`/`.stabstr` sections.
- Study notes: separate the “generic symbol API” half from the “STABS source lookup” half. For the STABS path, pay attention to compilation-unit string table switching (`stroff`), index-table precomputation, and the cached fast path keyed by address range.

## `sources/binutils-gdb/bfd/sysdep.h`
- Purpose: BFD-wide host abstraction header that must be included instead of `config.h`; it centralizes libc/system headers, missing declarations, portability constants, and localization glue.
- Important configuration: includes `config.h`, `fopen-bin.h` or `fopen-same.h`, `filenames.h`; defines fallback `O_*`, `SEEK_*`, `MAP_*`, `offsetof`, `getuid`, `getgid`; declares missing libc APIs (`ffs`, `stpcpy`, `strtoull`, `ftello*`, `fseeko*`) when configure says declarations are absent.
- Dependencies: almost every BFD source includes this first. It expects configure-generated feature macros such as `HAVE_SYS_TYPES_H`, `ENABLE_NLS`, `USE_BINARY_FOPEN`, `HAVE_DECL_*`.
- Integration role: provides a stable portability baseline so backend files can use common APIs without repeating feature checks. The NLS block also forces BFD to use its own gettext domain rather than inheriting a caller’s domain.
- Risks: changing fallback macros here has library-wide impact; the `_LIBINTL_H` / `_LIBGETTEXT_H` suppression trick is subtle but necessary for `--disable-nls`; any mismatch between configure probes and actual system headers can break prototypes or cause ABI-signature drift.
- Study notes: this file is infrastructure, not algorithmic logic. The most relevant behavior to remember is “include `sysdep.h`, not `config.h`” and that `_()` is defined here for all BFD code.

## `sources/binutils-gdb/bfd/targets.c`
- Purpose: global registry and selection logic for BFD target vectors, plus core documentation for the `bfd_target` vtable shape.
- Important symbols: `_bfd_target_vector`, `bfd_target_vector`, `bfd_default_vector`, `_bfd_associated_vector`, `bfd_target_match[]`, `find_target`, `bfd_set_default_target`, `bfd_find_target`, `bfd_get_target_info`, `bfd_target_list`, `bfd_iterate_over_targets`, `bfd_flavour_name`.
- Dependencies: consumes many externally defined `bfd_target` instances from back-end files; uses `fnmatch` for triplet matching and generated `targmatch.h` for config-triplet mapping. The big doc block also defines the jump-table macro contracts used throughout BFD.
- Integration role: this is the front door for selecting object-format handlers during open/probe. It also exposes enumeration APIs and basic metadata queries used by tools and linkers.
- Risks: the static vector is compile-time configured with many `#ifdef`s, so build configuration materially changes target resolution; ambiguous names are resolved by linear search order and optional associated-vector preference elsewhere; `bfd_get_target_info` uses a fixed 50-byte stack buffer when trimming hyphenated target names.
- Study notes: read this in two layers: first the long `bfd_target` API contract, then the concrete runtime selection code. The generated `bfd_target_match[]` bridge is important for understanding triplet-to-vector resolution.

## `sources/binutils-gdb/bfd/targmatch.sed`
- Purpose: build-time `sed` script that extracts and transforms target-triplet mapping data into `targmatch.h`.
- Important transformations: drops everything outside the marked `START OF targmatch.h` / `END OF targmatch.h` region, preserves selected `#if/#endif`, strips most other preprocessor lines, flattens shell-style `|` alternations into `{ "triplet", NULL },` entries, and emits conditional vector bindings keyed by `targ_defvec=...`.
- Dependencies: expects a very specific input format, likely the relevant block from `config.bfd`; output is consumed by `targets.c` via `#include "targmatch.h"`.
- Integration role: this is purely tooling, but it directly shapes runtime target matching because `find_target` consults the generated table after exact-name lookup fails.
- Risks: brittle text processing; small upstream formatting changes in the source file can silently break generated mappings. The script relies on pattern-space/hold-space sequencing and sentinel rewrites like `KEEP #if`.
- Study notes: understanding this file is useful when target-triplet resolution looks wrong at runtime; the generated table is not handwritten, so bugs may originate in this transformation stage.

## `sources/binutils-gdb/bfd/tekhex.c`
- Purpose: full BFD backend for Extended Tektronix Hex files, supporting data and symbol records but not relocations.
- Important symbols: `tekhex_init` builds the checksum lookup table; `find_chunk`/`insert_byte`/`move_section_contents` implement sparse paged storage; `first_phase` parses records and synthesizes sections/symbols; `pass_over` scans the text format; `tekhex_object_p`, `tekhex_get_section_contents`, `tekhex_set_section_contents`, `tekhex_write_object_contents`; `tekhex_vec` publishes the target.
- Dependencies: uses generic BFD section/symbol machinery, libiberty hex helpers, and many generic jump-table implementations. Data is stored in `abfd->tdata.tekhex_data` with chunked sparse memory and a linked symbol list.
- Integration role: enables objdump/objcopy/BFD clients to read TekHex inputs into synthetic sections and symbols, and to emit TekHex by collecting section contents and output symbols until final write.
- Risks: parser is permissive but format-specific; section synthesis can create alternate code/data sections with identical names; section sizes are rejected if the high bit is set, guarding fuzz cases but also embedding a 32-bit-ish limit; sparse storage ignores zero bytes on insert, so semantic dependence on explicit zero initialization would be invisible.
- Study notes: the backend is read-pass first, then lazy section-content access from sparse chunks. Output is “collect then splurge,” not streaming. Symbol subtype handling (`'2'/'6'` absolute, `'3'/'7'` code, `'4'/'8'` data) is central to understanding emitted symbol classes.

## `sources/binutils-gdb/bfd/trad-core.c`
- Purpose: BFD backend for traditional Unix core files built from a `struct user` plus raw data/stack pages.
- Important symbols: `struct trad_core_struct`, `trad_unix_core_file_p`, `trad_unix_core_file_failing_command`, `trad_unix_core_file_failing_signal`, `core_trad_vec`; helper macros `core_upage`, `core_datasec`, `core_stacksec`, `core_regsec`.
- Dependencies: depends on host `struct user`, page-size macros (`NBPG`, `UPAGES`), optional target-specific macros like `TRAD_CORE_USER_OFFSET`, `TRAD_CORE_DSIZE_INCLUDES_TSIZE`, `HOST_*_START_ADDR`, and `TRAD_UNIX_CORE_FILE_FAILING_SIGNAL`. Includes `libaout.h` before `<sys/user.h>`.
- Integration role: probes whether an input is a traditional core file, validates file size against page counts, then synthesizes `.stack`, `.data`, and `.reg` sections so debuggers/tools can inspect dumped process state.
- Risks: strongly host- and macro-dependent; backend stores `u_ar0` indirectly by setting `.reg` section VMA negative to that pointer value, which is clever but non-obvious; byte-swap accessors are intentionally aborting because this target is not meant for generic endianness conversions.
- Study notes: the key model is “represent core contents as synthetic sections.” The comments around `.reg` are especially important because they explain how GDB is expected to recover register locations despite differing kernel conventions.

## `sources/binutils-gdb/bfd/vax1knetbsd.c`
- Purpose: macro-only configuration shim for a NetBSD/VAX a.out-style backend with 1 KB page size.
- Important configuration: `TARGET_PAGE_SIZE 1024`, `SEGMENT_SIZE TARGET_PAGE_SIZE`, `DEFAULT_ARCH bfd_arch_vax`, `DEFAULT_MID M_VAX_NETBSD`, `TARGETNAME "a.out-vax1k-netbsd"`, `MY(OP) CONCAT2 (vax_aout_1knbsd_,OP)`.
- Dependencies: includes `netbsd.h`, which presumably expands these macros into the actual backend implementation; explicitly undefines `TARGET_IS_BIG_ENDIAN_P` and sets `BYTES_IN_WORD 4`.
- Integration role: one of the many backend instantiation stubs that parameterize shared a.out code via preprocessor constants.
- Risks: behavior is almost entirely hidden in `netbsd.h`; mistakes in macro values change ABI/layout-sensitive details like paging and machine ID.
- Study notes: treat this as backend specialization metadata, not standalone logic. Compare with the 4 KB variant to see what actually changes.

## `sources/binutils-gdb/bfd/vaxnetbsd.c`
- Purpose: macro-only configuration shim for a NetBSD/VAX a.out-style backend with 4 KB page size.
- Important configuration: `TARGET_PAGE_SIZE 0x1000`, `SEGMENT_SIZE TARGET_PAGE_SIZE`, `DEFAULT_ARCH bfd_arch_vax`, `DEFAULT_MID M_VAX4K_NETBSD`, `TARGETNAME "a.out-vax-netbsd"`, `MY(OP) CONCAT2 (vax_aout_nbsd_,OP)`.
- Dependencies: same shared `netbsd.h` template model as `vax1knetbsd.c`; also sets `BYTES_IN_WORD 4` and clears `TARGET_IS_BIG_ENDIAN_P`.
- Integration role: defines a distinct BFD target name and machine/page-size profile for another NetBSD/VAX binary variant.
- Risks: same template-driven risk profile as the 1 KB file; page size and `DEFAULT_MID` are the substantive ABI-sensitive differentiators.
- Study notes: this file is best studied alongside `vax1knetbsd.c`; the contrast shows the template parameters likely governing segment/page layout in generated backend code.

## `sources/binutils-gdb/bfd/verilog.c`
- Purpose: BFD backend for Verilog hex memory dump files, supporting address/data emission only.
- Important symbols: global knobs `VerilogDataWidth` and `VerilogDataEndianness`; `verilog_set_section_contents` collects output records into an address-sorted list; `verilog_write_address`, `verilog_write_record`, `verilog_write_section`, `verilog_write_object_contents`; `verilog_mkobject`; `verilog_vec`.
- Dependencies: uses BFD allocators/sections, `safe-ctype` hex helpers, and generic no-symbol/no-reloc/no-link jump tables. Unlike `tekhex`, this file only shows output support; no object probe/read implementation is registered.
- Integration role: lets tools like `objcopy` serialize section data into Verilog memory files, with configurable word width and endian presentation.
- Risks: output-only in this visible code path; section writes are sorted by LMA, not VMA; `verilog_write_record` enforces a fixed small line buffer and assumes max 16 octets per emitted chunk; writes ignore non-alloc/non-load sections and require address alignment to `VerilogDataWidth`.
- Study notes: the key detail is how output formatting changes with width and endianness. Little-endian multi-byte mode reverses byte order within each emitted word, while big-endian mode preserves order and spaces by width.

## `sources/binutils-gdb/bfd/version.h`
- Purpose: generated/public version metadata for libbfd and related tool version strings/sonames.
- Important symbols: `BFD_VERSION_DATE 20260522`, `BFD_VERSION @bfd_version@`, `BFD_VERSION_STRING @bfd_version_package@ @bfd_version_string@`, `REPORT_BUGS_TO @report_bugs_to@`.
- Dependencies: values are filled by configure/build-time substitution except the checked-in date macro, which comments say is bot-updated daily during development.
- Integration role: central source for BFD version/date identity embedded into tools and shared-library sonames during development builds.
- Risks: date churn intentionally affects sonames in development, so downstream packaging/build reproducibility must account for it; this file is partially generated/substituted, so source view may not match post-configure output exactly.
- Study notes: the comments matter as much as the macros: the date is a deliberate ABI/versioning signal, not incidental metadata.

## `sources/binutils-gdb/bfd/version.m4`
- Purpose: single-source m4 definition of the BFD release/development version number.
- Important configuration: `m4_define([BFD_VERSION], [2.46.50])`.
- Dependencies: consumed by autotools/build scripts to substitute version values into generated headers and tool metadata.
- Integration role: feeds the versioning pipeline behind `version.h` and probably package/soname strings elsewhere in the build.
- Risks: trivial file, but version bumps here propagate widely across produced binaries and libraries.
- Study notes: this is the canonical human-edited semantic version input; `version.h` adds generated/date-based context on top.
