## `sources/elfutils/src/Makefile.am`
Purpose: automake build recipe for the `src/` command-line tools in elfutils. It defines which binaries/scripts are built, how they link against internal libraries, and a few generated helper artifacts.

Important symbols/configuration:
- `bin_PROGRAMS`: core utilities like `readelf`, `addr2line`, `ar`, `elfcmp`, `elfcompress`, `elfclassify`, plus optional `stacktrace`.
- `AM_CPPFLAGS`: pulls headers from sibling libraries such as `libelf`, `libdw`, `libebl`, `libdwfl`, `libasm`, `debuginfod`.
- `AM_LDFLAGS`: uses `-rpath-link` into local build outputs; adds `$(STACK_USAGE_NO_ERROR)`.
- `BUILD_STATIC` and `LIBDEBUGINFOD` choose static vs shared internal libs and whether `libdebuginfod` is linked.
- `DEMANGLE` gates `demanglelib = -lstdc++`.
- `USE_LOCKS` adds `libthread.a` and `threadlib.h`.
- `readelf_no_Wstack_usage` etc. disable stack-usage warnings for specific programs.
- `make-debug-archive` is generated from `.in` by substituting transformed install names.

Dependencies/integration:
- Central glue layer between CLI tools and internal elfutils libraries: `libelf`, `libdw`, `libebl`, `libeu`, `libasm`, optional `libdebuginfod`.
- `libar.a` is a local support library used by `ar` and `ranlib`.

Risks:
- Static link recipes encode transitive dependencies manually (`-lz`, `-ldl`, `-lpthread`, curl/json/crypto), so mismatches can break certain configurations.
- Generated manifests (`libar.manifest`, `libthread.manifest`) are build-time artifacts; stale or missing cleanup could confuse packaging/debugging.
- Conditional builds (`ENABLE_STACKTRACE`, `BUILD_STATIC`, `DEMANGLE`) mean feature presence depends heavily on configure-time options.

Study notes:
- Good entry point for understanding which source file becomes which tool and which internal libraries each tool depends on.
- The final `installcheck-binPROGRAMS` rule enforces `--help` and `--version` behavior for installed binaries.

## `sources/elfutils/src/addr2line.c`
Purpose: implements elfutils `addr2line`, resolving addresses, symbols, functions, inline call chains, and source locations from DWARF/ELF data via `libdwfl`.

Important symbols/configuration:
- Global output flags: `print_addresses`, `only_basenames`, `use_comp_dir`, `show_flags`, `show_functions`, `show_symbols`, `show_symbol_sections`, `show_inlines`, `demangle`, `pretty`, `just_section`.
- `parse_opt()`: configures GNU-style and binutils-compatible CLI behavior.
- `handle_address()`: main parser/dispatcher for each address-like input; supports raw hex, `(section)+offset`, and `symbol+offset`.
- `print_dwarf_function()`: prefers DWARF scope info over plain symbol names; handles `DW_TAG_inlined_subroutine`.
- `print_addrsym()`: prints symbol and optionally section names from ELF symbol/relocation metadata.
- `adjust_to_section()`: rebases offsets relative to a named section, requiring exactly one module loaded.
- `get_addr_width()`: infers 32/64-bit formatting width from ELF class.
- `symname()`: optional GNU v3 ABI demangling behind `USE_DEMANGLE`.

Dependencies/integration:
- Uses `dwfl_standard_argp()` to share standard module-selection/process-core options with other elfutils tools.
- Relies on `libdwfl` for module/source lookup and `libdw` for CU/scope/line-table traversal.
- Pulls demangling from C++ ABI support when enabled.

Risks:
- Many flows assume `Dwfl_Module *mod` exists; malformed or unmatched addresses could stress null-handling paths.
- `get_addr_width()` caches width statically, so mixed 32/64-bit module scenarios in one process may print later addresses with the first-seen width.
- Symbol parsing accepts multiple syntaxes; ambiguous user input may resolve differently than expected.
- Inline reporting depends on DWARF completeness and may degrade to `??:0`.

Study notes:
- Good example of elfutils’ “DWARF first, ELF fallback” design.
- Inline expansion printing is split: initial symbol/function line in `print_dwarf_function()`, then call-site chain emission later in `handle_address()`.
- `debugpred.h` inclusion indicates optional branch-prediction instrumentation at build time.

## `sources/elfutils/src/ar.c`
Purpose: full `ar` implementation for creating, listing, extracting, deleting, moving, and replacing archive members, with symbol-table regeneration support.

Important symbols/configuration:
- Operation enum: `oper_delete`, `oper_move`, `oper_print`, `oper_qappend`, `oper_replace`, `oper_list`, `oper_extract`.
- Modifiers: `verbose`, `preserve_dates`, `instance_specifed`, `dont_replace_existing`, `allow_truncate_fname`, `force_symtab`, `suppress_create_msg`, `full_path`, `update_newer`, `ipos`.
- `parse_opt()`: enforces one command and records modifiers.
- `open_archive()`: opens file and optionally creates `Elf *` with `ELF_C_READ_MMAP` / `ELF_C_RDWR_MMAP`.
- `do_oper_extract()`, `do_oper_delete()`, `do_oper_insert()`: core operation handlers.
- `write_member()`: copies existing archive ranges while patching headers for long-name table references.
- `remember_long_name()`: delegates long-name handling to `arlib_add_long_name()`.
- `no0print()`: formats fixed-width archive header fields without trailing NUL.

Dependencies/integration:
- Uses `libelf` archive iteration APIs (`elf_begin`, `elf_next`, `elf_getarhdr`, `elf_rawfile`).
- Uses `arlib` for archive symbol table and long-name table generation.
- Shares `-D/-U` flags through `arlib_argp_children`.

Risks:
- Uses `alloca` for many transient `struct armem` nodes and arrays; very large archives or member lists could pressure stack.
- Filename truncation fallback under `ENAMETOOLONG` is lossy and can silently target truncated names if allowed.
- Archive rewrite paths are complex and manually preserve ownership/mode; failures mid-rewrite rely on temp-file cleanup correctness.
- `update_newer` compares archive member time against archive file `st.st_mtime`, not a per-member source timestamp baseline from the archive itself, which is subtle and worth verifying semantically.

Study notes:
- Core data model is “read old archive, build member list and symbol tables, rewrite whole archive”.
- `force_symtab` during extraction/listing is notable: even read-like operations can trigger archive rewrite if the index must be regenerated.
- Archive contents `/` and `//` are treated specially as symbol and long-name tables.

## `sources/elfutils/src/arlib-argp.c`
Purpose: shared `argp` option fragment for `ar`/`ranlib` deterministic archive output flags.

Important symbols/configuration:
- Global `arlib_deterministic_output = DEFAULT_AR_DETERMINISTIC`.
- `parse_opt()`: `-D` forces zeroed uid/gid/date; `-U` restores real metadata.
- `help_filter()`: annotates whichever mode matches `DEFAULT_AR_DETERMINISTIC` as `(default)`.
- `arlib_argp_children[]`: exported child argp array for consumers.

Dependencies/integration:
- Consumed by `ar.c` (and likely `ranlib.c`, not shown) through `arlib_argp_children`.
- Depends on `DEFAULT_AR_DETERMINISTIC` from configuration headers.

Risks:
- `text_for_default()` allocates help text with `asprintf`; on failure it falls back to original string, which is safe but means help output may vary under memory pressure.
- Shared global state means option parsing order matters if reused in-process.

Study notes:
- This is the small switchboard that connects CLI flags to archive metadata normalization in `arlib.c` and `ar.c`.

## `sources/elfutils/src/arlib.c`
Purpose: support library for constructing archive symbol tables and long-name tables in GNU/Linux `ar` format.

Important symbols/configuration:
- Global `struct arlib_symtab symtab`.
- `arlib_init()`: initializes three obstacks and seeds synthetic archive-member headers for `/` and `//`.
- `arlib_finalize()`: seals obstacks, pads to even lengths, writes archive header `ar_size`, fills symbol-count word, and adjusts symbol offsets for inserted tables.
- `arlib_fini()`: frees obstack storage.
- `arlib_add_symref()`: appends a symbol name and little-endian offset entry.
- `arlib_add_symbols()`: scans ELF sections and extracts exportable symbols from `SHT_SYMTAB` for `ET_REL` or `SHT_DYNSYM` for `ET_EXEC`/`ET_DYN`.

Dependencies/integration:
- Used by archive-manipulation tools to rebuild `/` symbol table and `//` long-name table.
- Depends on `libelf`/`gelf` for ELF iteration and `libeu`/`system.h` helpers.
- Honors `arlib_deterministic_output` from `arlib-argp.c`.

Risks:
- Symbol offsets are stored as 32-bit values; very large archives are explicitly rejected.
- Endianness handling is manual via `le_bswap_32`; archive index encoding assumptions are embedded here.
- `arlib_add_symbols()` includes non-undefined symbols broadly; compatibility is intentional but may include symbols from executables/DSOs that some tools wouldn’t expect.

Study notes:
- The key archive-layout subtlety is offset rebasing in `arlib_finalize()`: symbol-member offsets are corrected after total synthetic table sizes are known.
- Obstacks are used to avoid repeated reallocations while building variable-length binary blobs.

## `sources/elfutils/src/arlib.h`
Purpose: public interface and shared constants/types for archive symbol-table support code.

Important symbols/configuration:
- Exports `arlib_deterministic_output`, `arlib_argp_children`, and global `symtab`.
- `MAX_AR_NAME_LEN`: archive header inline-name limit minus trailing `/`.
- `AR_HDR_WORDS`: number of `uint32_t` words occupying `struct ar_hdr`.
- `le_bswap_32`: endian helper for archive symbol table word encoding.
- `struct arlib_symtab`: owns symbol-offset/name and long-name obstacks plus finalized pointers/lengths.
- Function prototypes for init/finalize/fini and symbol/long-name insertion.

Dependencies/integration:
- Included by `ar.c`, `arlib.c`, `arlib2.c`, and other archive-related tools.
- Couples archive tooling to `libelf`, `obstack`, `<ar.h>`, and host endianness headers.

Risks:
- Header exposes mutable global state (`symtab`, `arlib_deterministic_output`), so library use is not reentrant/thread-safe.
- `le_bswap_32` naming is slightly counterintuitive: on little-endian it swaps, implying archive table words are stored big-endian-like relative to host representation; readers need to follow usage carefully instead of trusting the macro name.

Study notes:
- Read alongside `arlib.c`; this header mainly documents the binary-format assumptions and shared state model.

## `sources/elfutils/src/arlib2.c`
Purpose: tiny helper implementing long-file-name table insertion for archives.

Important symbols/configuration:
- `arlib_add_long_name(const char *filename, size_t filenamelen)`: appends `filename` plus `"/\n"` to `symtab.longnamesob` and returns offset relative to the long-name archive member payload.

Dependencies/integration:
- Called from `ar.c` through `remember_long_name()`.
- Depends on global `symtab` initialized by `arlib_init()`.

Risks:
- No deduplication: repeated long names are appended repeatedly.
- Assumes `symtab.longnamesob` is initialized and live.

Study notes:
- Very small, but central to how `ar` encodes names that do not fit in `struct ar_hdr.ar_name`.

## `sources/elfutils/src/debugpred.h`
Purpose: optional destructor-based reporting hook for branch-prediction debugging instrumentation.

Important symbols/configuration:
- Entire body is gated by `#if DEBUGPRED`.
- Extern linker-defined section markers: `__start_predict_data`, `__stop_predict_data`, `__start_predict_line`, `__start_predict_file`.
- `predprint()` destructor walks recorded counters and prints wrong/correct prediction counts, flagging suspicious sites.

Dependencies/integration:
- Included at the end of several tools; build system injects `-DDEBUGPRED=@DEBUGPRED@`.
- Requires matching instrumentation/linker section machinery elsewhere; this header only prints accumulated data.

Risks:
- Destructor runs at process teardown, so output can interleave with normal program output.
- Depends on exact linker symbol availability when `DEBUGPRED` is enabled.

Study notes:
- Pure diagnostics feature; not part of functional tool behavior unless special build configuration enables it.

## `sources/elfutils/src/elfclassify.c`
Purpose: standalone classifier for ELF-related files, archives, compressed/embedded ELF payloads, and semantic categories such as executable/shared/debug-only/kernel-module.

Important symbols/configuration:
- File/open state: `current_path`, `file_fd`, `elf`, `issue_found`.
- Verbosity and mode flags: `verbose`, `flag_only_regular_files`, `flag_any_ar_member`, `flag_compressed`, `flag_stdin`, `flag_print`, `flag_print_matching`.
- Classification state captured by booleans such as `has_program_load`, `has_dynamic`, `has_soname`, `has_pie_flag`, `has_dt_debug`, `has_symtab`, `has_debug_sections`, `has_modinfo`, `has_gnu_linkonce_this_module`.
- `run_classify()`: populates the above by parsing ELF header, program headers, sections, and dynamic tags.
- Predicate family: `is_loadable`, `is_shared`, `is_executable`, `is_program`, `is_library`, `is_debug_only`, `is_linux_kernel_module`, etc.
- `requirements[]`: per-classification positive/negative constraints selected by CLI.
- `check_ar_members()`: when `--any-ar-member` is set, requires at least one archive member to satisfy checks.

Dependencies/integration:
- Uses `libelf`, `gelf`, and `dwelf_elf_begin()` for compressed/embedded ELF handling.
- Operates as a filter tool: can read file lists from argv or stdin and optionally print matching/non-matching paths.

Risks:
- Classification heuristics intentionally encode policy, not just format facts; ambiguous ET_DYN cases can classify as both program and library depending on evidence.
- `check_ar_members()` has a suspicious `realloc(current_path, path_size)` where `current_path` points to `ar_path`, not the allocated `full_path`; that looks like a real bug in reallocation target management.
- Global mutable state makes reasoning about nested flows important, especially archive-member iteration.

Study notes:
- Best place in this subset to study elfutils’ semantic interpretation of ELF, especially PIE vs DSO ambiguity.
- Exit-status contract is explicitly encoded: `0/1/2` distinguish match failure from environmental errors.

## `sources/elfutils/src/elfcmp.c`
Purpose: compares two ELF files for semantic equality of relevant content, ignoring strip-removable sections and supporting a few relaxed comparison modes.

Important symbols/configuration:
- CLI flags: `quiet`, `verbose`, `gaps`, `hash_inexact`, `ignore_build_id`.
- `open_file()`: opens ELF and matching backend (`Ebl`) for strip/copy-reloc logic.
- Main comparison phases:
  1. compare ELF header / counts / important sections;
  2. optionally compare uncovered loadable-segment gaps.
- `search_for_copy_reloc()`: special-case symbol-size differences for undefined symbols referenced by copy relocations.
- `hash_content_equivalent()`: treats `SHT_HASH` bucket permutations as equal when `--hash-inexact` is enabled.
- `regioncompare()`: sorts section-covered regions for gap analysis.

Dependencies/integration:
- Uses `libelf`, `gelf`, and `libebl` backend helpers such as `ebl_section_strip_p()` and `ebl_copy_reloc_p()`.
- Includes internal headers `elf-knowledge.h` and `libeblP.h`, so this tool is closely tied to elfutils internals rather than only public APIs.

Risks:
- Section comparison expects important sections in matching order; reordered-but-equivalent layouts will fail in many cases.
- `regioncompare()` never returns `0`, even for equal `from` values, which is acceptable for many qsort uses but is not a strict comparator.
- Gap comparison logic is sensitive to section/segment mapping assumptions and only runs in `gaps_match` mode.
- Quiet mode still uses exit status only; debugging actual mismatches then requires rerun without `-q`.

Study notes:
- This is a semantic comparator, not a bytewise comparator.
- Special handling for notes and symbol tables shows where ELF equivalence is subtle: build IDs, copy relocations, and SysV hash bucket ordering.

## `sources/elfutils/src/elfcompress.c`
Purpose: compresses or decompresses selected ELF sections, supporting ELF gABI zlib/zstd compression and GNU `.zdebug*` style renaming/compression.

Important symbols/configuration:
- Global flags: `verbose`, `force`, `permissive`, `foutput`, `type`.
- Compression enum `ch_type`: `NONE`, `ZLIB`, `ZSTD`, `ZLIB_GNU`; `UNSET` for defaulting.
- Pattern list `struct section_pattern` with `add_pattern()`/`free_patterns()`; default pattern is `.?(z)debug*`.
- `parse_opt()`: validates output-file constraints and chooses compression type.
- `section_name_matches()`: extended glob matching via `fnmatch(..., FNM_EXTMATCH)`.
- `compress_section()`: unified wrapper over `elf_compress()` / `elf_compress_gnu()`.
- `get_section_chtype()`: infers current compression from `SHF_COMPRESSED` or `.zdebug` naming.
- `process_file()`: three-pass rewrite pipeline:
  1. inspect sections and decide changes/layout/name adjustments,
  2. build a new ELF while transforming section payloads,
  3. fix up string-table references, symbol names, offsets, and optional recompression.

Dependencies/integration:
- Uses `libelf`, `gelf`, `dwelf` string-table builder APIs, and `ebl`/`dwelf` headers from elfutils.
- Rewrites whole ELF files, optionally preserving layout with `ELF_F_LAYOUT`.
- Handles cases where section-header string table and symbol table must be temporarily decompressed and rebuilt.

Risks:
- Complex state machine around section-name conversion and temporary decompression/recompression; the shstrtab/symtab cases are particularly delicate.
- GNU-style compression is name-sensitive: `.debug*` becomes `.zdebug*`; incorrect renaming would break references.
- The tool refuses archives and non-ELF files explicitly.
- Output rewrite is all-or-nothing; failures after temp creation rely on cleanup/rename correctness.

Study notes:
- Strong example of structural ELF rewriting rather than in-place mutation.
- The “adjust names” path is the most important part to follow: section-name table and any symtab sharing that string table must be rebuilt consistently.
- `permissive` maps to `ELF_F_PERMISSIVE`, so malformed inputs may still be rewritten under relaxed rules.
