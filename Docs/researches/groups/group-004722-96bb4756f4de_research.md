## `sources/elfutils/tests/backtrace.c`
Purpose: Linux-focused unwinding test driver that attaches to a traced process/thread set, dumps modules and frames, and asserts a specific call-stack shape around signal delivery. Important symbols: `callback_verify`, `frame_callback`, `thread_callback`, `exec_dump`, `pid_to_dwfl`, `report_pid`, plus the disabled `RAISE_JMP_PATCHING` path that can ptrace-edit RIP to the `jmp` symbol. Dependencies/integration: `libdwfl`, `ptrace`, `/proc`, `argp`, ELF header inspection, and a companion executable passed via `--backtrace-exec`; risk is high platform/compiler sensitivity, with several frame-number adjustments explicitly compensating for libc, signal trampoline, and unwinder variation. Study note: this is a good map of how elfutils tests live-process unwinding robustness rather than just API success.

## `sources/elfutils/tests/buildid.c`
Purpose: tiny CLI that opens one or more ELF files and prints the GNU build ID via `dwelf_elf_gnu_build_id`. Important symbols: `elf_begin`, `dwelf_elf_gnu_build_id`, the `len` switch handling “no note”, error, or byte-dump. Dependencies/integration: `libelf`, `libdwelf`, plain fd I/O; risk is minimal and mostly about hard exit on API failure. Study note: this is a canonical “note extraction” sample for elfutils.

## `sources/elfutils/tests/cleanup-13.c`
Purpose: regression test for DWARF expression handling in unwinder CFI, adapted from a GCC testcase and made to abort for external inspection instead of doing a real forced unwind. Important symbols/config: the dense `OP_*` macro table, `CFI_PROGRAM`, architecture-specific `CFI_ESCAPE` inline asm for x86/x86_64, and the `cleanup` attribute path through `doit`/`callme`. Dependencies/integration: `_Unwind` headers, compiler `.cfi_escape` support, endian-sensitive byte encoders; risk is extreme compiler/arch coupling and reliance on assembler CFI semantics. Study note: this file is more about generating pathological unwind expressions than about normal C logic.

## `sources/elfutils/tests/coverage.sh`
Purpose: post-build coverage summarizer for elfutils subdirectories using `.gcno/.gcda` files and `gcov`. Important symbols/config: optional `-v`, per-directory loop, `gawk` parsing of `gcov` output, and “unused file” reporting when `.gcda` is absent. Dependencies/integration: bash, `gcov`, `gawk`, build-tree layout one level up; risk is brittle text parsing and assumptions about source extensions being only `.c` or `.cxx`. Study note: this is build/test tooling, not library logic.

## `sources/elfutils/tests/cu-dwp-section-info.c`
Purpose: CLI probe for `dwarf_cu_dwp_section_info`, printing split-DWARF package section offsets and sizes per CU. Important symbols: `dwarf_get_units`, `SECTION_INFO` macro, `DW_SECT_*` selectors. Dependencies/integration: `libdw`, fd-based DWARF open, DWP-capable debug inputs; risk is immediate process exit on first unusable file. Study note: useful for understanding elfutils’ packaged-DWARF section mapping surface.

## `sources/elfutils/tests/debug-ranges-no-lowpc.s`
Purpose: handcrafted assembly fixture defining a CU with `DW_AT_ranges` but no `DW_AT_low_pc`, plus a build-id note. Important configuration: `.debug_info`, `.debug_abbrev`, and `.debug_ranges` contents, especially the base-address-selection entry `0xffffffffffffffff` followed by range pairs. Dependencies/integration: consumed by tests of DWARF range parsing edge cases. Risk/study note: this is intentionally synthetic and malformed/edge-oriented, so downstream behavior is about parser resilience, not well-formed producer output.

## `sources/elfutils/tests/debugaltlink.c`
Purpose: CLI that prints `.gnu_debugaltlink` filename and build ID from DWARF containers via `dwelf_dwarf_gnu_debugaltlink`. Important symbols: `dwarf_begin`, `dwelf_dwarf_gnu_debugaltlink`, hex dump of returned ID bytes. Dependencies/integration: `libdw`, `libdwelf`; risk is hard failure on API error but otherwise straightforward. Study note: companion to `buildid.c` and `debuglink.c`, covering alternate debug references.

## `sources/elfutils/tests/debuginfod-subr.sh`
Purpose: shared bash helper library sourced by debuginfod integration tests. Important symbols/config: dependency checks (`curl`, `rpm2cpio`, `cpio`, `bzcat`, `ss`, `bsdtar`), `cleanup`, `err`, `wait_ready{,4}`, `archive_test`, `get_ports`, and the `ldpath` extraction trick via `testrun`. Dependencies/integration: `test-subr.sh`, test env vars like `srcdir`, `abs_top_builddir`, debuginfod HTTP metrics endpoints; risk is shell-global state, random port races, and strong dependence on external tools and test conventions. Study note: this is the operational backbone for the debuginfod test suite.

## `sources/elfutils/tests/debuginfod-tars/bighello-sources/bighello.c`
Purpose: trivial source artifact for debuginfod source-archive tests, likely stressing long path handling. Important symbols: the extremely deep include path and `printf("%s\n", HELLO)`. Dependencies/integration: paired with `bighello.h` inside tar fixtures. Risk/study note: its value is path shape, not program behavior.

## `sources/elfutils/tests/debuginfod-tars/bighello-sources/bighello.h`
Purpose: header fixture supplying the `HELLO` string for source-archive tests. Important symbol: `char *HELLO = "hello";`. Risk: defining a non-`const` global in a header would create multiple-definition issues if included in more than one translation unit, but here it is clearly a controlled fixture. Study note: intentionally simple.

## `sources/elfutils/tests/debuginfod-tars/pacman-sources/hello.c`
Purpose: minimal source file used as another debuginfod source archive sample. Important symbol: `main` prints `hello`. Dependencies/integration: plain C fixture, probably used to validate source extraction paths. Risk/study note: no logic beyond being retrievable content.

## `sources/elfutils/tests/debuginfod_build_id_find.c`
Purpose: tests that `dwfl_module_getdwarf` can trigger debuginfo lookup for an offline module when local `debuginfo_path` is empty. Important symbols/config: static `Dwfl_Callbacks cb`, `dwfl_report_offline`, `expect_pass = strcmp(argv[3], "0")`, and assertion on returned `Dwarf *`. Dependencies/integration: `libdwfl` plus debuginfo lookup configuration from the environment; risk is argument indexing with no validation and total reliance on side effects outside the file. Study note: this isolates debuginfo resolution behavior, not symbolization.

## `sources/elfutils/tests/debuglink.c`
Purpose: prints `.gnu_debuglink` filename and CRC using `dwelf_elf_gnu_debuglink`. Important symbols: `dwelf_elf_gnu_debuglink`, `GElf_Word crc`, per-file loop. Dependencies/integration: `libelf`/`libdwelf`; risk is minimal and output-only. Study note: together with `buildid.c` and `debugaltlink.c`, this covers the three common external-debug reference forms.

## `sources/elfutils/tests/declfiles.c`
Purpose: walks DIE trees and prints declaration file/line/column metadata from `dwarf_decl_file` and related APIs. Important symbols: recursive `walk_tree`, skeleton-unit handling via `unit_type == DW_UT_skeleton ? &subdie : &cudie`, and the formatted `name@file:line:col` output. Dependencies/integration: `libdw`, recursive DIE navigation; risk is deep recursion on very large DIE trees. Study note: good reference for how file/line metadata is attached across normal and skeleton units.

## `sources/elfutils/tests/deleted-lib.c`
Purpose: helper library for deleted-binary/process tests; keeps a process alive inside library code. Important symbol: `libfunc`, which sleeps and then executes empty inline asm to prevent tail-call optimization. Dependencies/integration: called from `deleted.c`. Study note: the asm barrier is the key detail because stack/proc inspection needs the frame to remain attributable to this function.

## `sources/elfutils/tests/deleted.c`
Purpose: spawns a child process that closes stdio, relaxes ptrace restrictions when possible, and then blocks in `libfunc`, while the parent prints the child PID. Important symbols/config: `fork`, `PR_SET_PTRACER_ANY`, `libfunc`, parent-side `printf("%d\n", pid)`. Dependencies/integration: Linux ptrace policy, companion shared library/executable handling elsewhere in tests. Risk: platform-specific ptrace behavior and deliberate orphan-style long sleep. Study note: this is a process-fixture generator, not a verification program.

## `sources/elfutils/tests/dwarf-die-addr-die.c`
Purpose: recursively validates that `dwarf_die_addr_die` round-trips DIE internal addresses back to equivalent DIEs across CUs, TUs, alt debug, and `dwarf_get_units` subdies. Important symbols: global `dwarf`, `check_die`, `check_dbg`, and comparisons of tag and CU offset. Dependencies/integration: `libdw` internals exposed through `die->addr`; risk is dependence on internal DIE-address stability, which is exactly what the test is probing. Study note: this is a strong coverage test of multiple DIE enumeration APIs converging on the same objects.

## `sources/elfutils/tests/dwarf-getmacros.c`
Purpose: macro-table dumper and regression test for `dwarf_getmacros`/`dwarf_getmacros_off`, supporting recursive imports and old/new DWARF macro formats. Important symbols: callback `mac`, recursive `include`, `getmacros`, and handling for `DW_MACRO_import`, `DW_MACRO_start_file`, define/undef opcodes. Dependencies/integration: `libdw` macro APIs, CU selection either by explicit offset or full scan. Risk: callback returns `DWARF_CB_ABORT` intentionally to drive token iteration, which is subtle if reused elsewhere. Study note: this is the clearest consumer example for the token-based macro iteration API.

## `sources/elfutils/tests/dwarf-getstring.c`
Purpose: exercises `dwarf_getstring` error paths and then sequentially prints the first 100 strings from a DWARF string section. Important symbols: explicit NULL-object and insane-offset assertions, `offset += len + 1` stepping. Dependencies/integration: `libdw`; risk is assuming at least 100 retrievable strings in the input. Study note: useful for understanding the raw string-table API contract and failure semantics.

## `sources/elfutils/tests/dwarf-ranges.c`
Purpose: dumps address ranges for a CU DIE selected by file and offset. Important symbols: `dwarf_offdie`, loop over `dwarf_ranges`, stderr printing of `start..end (base base)`. Dependencies/integration: `libdw`, caller must supply a valid CU DIE offset. Risk: almost no validation; it trusts the offset. Study note: compact example of the older range iteration interface.

## `sources/elfutils/tests/dwarf_default_lower_bound.c`
Purpose: verifies `dwarf_default_lower_bound` handles every known `DW_LANG_*` code from elfutils’ generated list. Important symbols/config: `known-dwarf.h`, `DWARF_ALL_KNOWN_DW_LANG`, `test_lang`, and the explicit bad-code check for `-1`. Dependencies/integration: tied to elfutils’ internal language table completeness. Risk/study note: if new language constants are added without table support, this test is meant to fail immediately.

## `sources/elfutils/tests/dwarf_language_lower_bound.c`
Purpose: same style as the previous file, but for `dwarf_language_lower_bound` and `DW_LNAME_*` names/codes. Important symbols/config: `DWARF_ALL_KNOWN_DW_LNAME`, `Dwarf_Word lang`, and lower-bound sanity checks. Dependencies/integration: same `known-dwarf.h` table machinery. Study note: covers the name-oriented language API rather than the default-language API.

## `sources/elfutils/tests/dwarfcfi.c`
Purpose: inspects `.debug_frame` CFI, locates the frame for each requested PC, and prints CFA/register recovery expressions. Important symbols: `op_name` built from `known-dwarf.h`, `print_detail`, `handle_address`, `dwarf_frame_cfa`, `dwarf_frame_register`. Dependencies/integration: `libdw` CFI parsing on an ELF/DWARF file; risk is output dependence on target ABI and frame data quality. Study note: this is a readable reference for interpreting CFI expressions as location/value rules.

## `sources/elfutils/tests/dwelf_elf_e_machine_string.c`
Purpose: parses numeric e_machine values and asserts `dwelf_elf_e_machine_string` returns a non-NULL description. Important symbols: `startswith`, `strtol` with hex/decimal handling, `assert (em == val)`. Dependencies/integration: `libdwelf`, `system.h`; risk is only integer-range parsing. Study note: pure lookup-table coverage.

## `sources/elfutils/tests/dwelfgnucompressed.c`
Purpose: finds old-style GNU-compressed `.zdebug*` sections and reports decompressed size via `dwelf_scn_gnu_compressed_size`. Important symbols: section scan with `elf_nextscn`, name lookup through `elf_strptr`, `startswith(".zdebug")`. Dependencies/integration: `libelf`, `libdwelf`, existing compressed ELF inputs. Study note: narrowly targets legacy GNU compression metadata.

## `sources/elfutils/tests/dwfl-addr-sect.c`
Purpose: resolves arbitrary addresses to module sections using `dwfl_module_address_section`. Important symbols: `handle_address`, `dwfl_standard_argp`, `dwfl_addrmodule`, adjusted section-relative address plus bias. Dependencies/integration: `libdwfl` session setup delegated to standard argp options. Risk: if `dwfl_addrmodule` returns NULL, the error path depends on downstream API behavior. Study note: handy example of section-level address mapping, not just symbol lookup.

## `sources/elfutils/tests/dwfl-bug-addr-overflow.c`
Purpose: regression test that module address lookup handles high and low 64-bit ranges without overflow/comparison bugs. Important symbols: three `dwfl_report_module` calls at widely separated addresses and exact `dwfl_addrmodule` assertions. Dependencies/integration: offline `Dwfl_Callbacks`; study note: this is a pure ordering/comparison test for module interval management.

## `sources/elfutils/tests/dwfl-bug-fd-leak.c`
Purpose: Linux-only stress test for file-descriptor leakage in repeated `dwfl_linux_proc_report` / ELF acquisition cycles. Important symbols/config: `setrlimit(RLIMIT_NOFILE, 32)`, `elfutils_open`, `dwfl_addrdwarf` fallback to `dwfl_module_getelf`, 5000 open/close iterations. Dependencies/integration: `/proc`, `libdwfl`, live self-inspection. Risk: environment-specific failures under restrictive `/proc` or rlimit behavior. Study note: this is operational-resource testing rather than semantic validation.

## `sources/elfutils/tests/dwfl-bug-getmodules.c`
Purpose: regression test for iterating modules while querying address->module inside the callback. Important symbols: `iterate`, `dwfl_getmodules`, saved continuation offset, `dwfl_addrmodule(arg, 0x2100)`. Dependencies/integration: synthetic modules only. Study note: probes iterator stability/reentrancy assumptions inside libdwfl.

## `sources/elfutils/tests/dwfl-bug-report.c`
Purpose: regression test that repeated `dwfl_report_begin`/`dwfl_report_end` cycles on one `Dwfl` object remain valid. Important symbols: simple five-iteration loop reporting a single module. Dependencies/integration: `libdwfl`; risk is none beyond surfacing lifecycle bugs. Study note: very targeted session-state coverage.

## `sources/elfutils/tests/dwfl-core-noncontig.c`
Purpose: validates `dwfl_core_file_report`/`dwfl_addrsegment` behavior for a core file containing non-contiguous mappings of the same shared object with another object in between. Important symbols: fixed address assertions for segment numbers 32, 33, 37, 40 and explanatory comment with mapping layout. Dependencies/integration: core-file ELF fixture passed as argv[1]. Study note: tests segment indexing, not symbolization.

## `sources/elfutils/tests/dwfl-proc-attach.c`
Purpose: Linux-only regression test that `dwfl_linux_proc_attach` works before any modules are reported, and that thread enumeration still succeeds. Important symbols: two sleeper threads, `proc_callbacks`, `thread_callback`, and the local `dlopen` override that forces libdebuginfod loading to fail. Dependencies/integration: `pthread`, `libdwfl`, proc attach; risk is deliberate symbol interposition (`dlopen`) that would be unsafe outside a test binary. Study note: the override documents a Valgrind/glibc interaction, not core library design.

## `sources/elfutils/tests/dwfl-report-elf-align.c`
Purpose: regression for incorrect base alignment in `dwfl_report_elf`. Important symbols: parsing `base` and `funcaddr`, `dwfl_report_elf`, `dwfl_addrmodule`, `dwfl_module_addrname`. Dependencies/integration: offline ELF reporting and a known symbol name supplied on the command line. Study note: this verifies address normalization against a real ELF image.

## `sources/elfutils/tests/dwfl-report-offline-memory.c`
Purpose: tests `dwfl_report_offline_memory` on in-memory ELF data, including rejection of `NULL,0` input and validation of module/section counts. Important symbols: `count_modules`, `count_sections`, file slurp into `malloc` buffer, `dwfl_module_getelf`. Dependencies/integration: `libdwfl`, `libelf`, caller-supplied expected counts. Risk: reads whole file into memory and assumes `read` returns the full size in one call. Study note: shows the memory-backed reporting path rather than fd-backed reporting.

## `sources/elfutils/tests/dwfl-report-segment-contiguous.c`
Purpose: regression test for segment coalescing in `dwfl_report_segment`. Important symbols: two adjacent `PT_LOAD` headers with different flags, `dwfl_report_segment`, and the permissive assertion that `dwfl_addrsegment(0x1000)` may be `1` or `2`. Dependencies/integration: synthetic phdr input only. Study note: this codifies that contiguous-segment behavior may legitimately collapse or preserve boundaries.

## `sources/elfutils/tests/dwfllines.c`
Purpose: cross-validates `libdwfl` source-line wrappers against raw `libdw` line APIs for every CU line row. Important symbols: `dwfl_nextcu`, `dwfl_getsrclines`, `dwfl_onesrcline`, `dwfl_dwarf_line`, and many field-by-field assertions (`addr`, line, column, flags, discriminator, source path). Dependencies/integration: fully initialized `Dwfl` via standard argp. Risk: large output and heavy dependence on precise line-table consistency. Study note: this is one of the best “wrapper parity” tests in the set.

## `sources/elfutils/tests/dwflmodtest.c`
Purpose: general libdwfl exploration tool that lists modules and optionally functions and inline instances. Important symbols/config: `show_functions`, `show_inlines`, `print_func`, `print_instance`, `list_module`, `print_module`, and `-f`/`-i` argp options layered on `dwfl_standard_argp()`. Dependencies/integration: `libdwfl` + `libdw`; risk is lots of output and recursive inline inspection on large DWARF corpora. Study note: broad survey utility for module/DWARF integration.

## `sources/elfutils/tests/dwflsyms.c`
Purpose: symbol-table explorer for libdwfl that cross-checks forward and reverse symbol resolution and relocation handling. Important symbols: `list_syms`, `dwfl_module_getsym`, `dwfl_module_getsym_info`, `dwfl_module_addrinfo`, `dwfl_module_relocate_address`, plus helpers for type/bind names and section-name lookup. Dependencies/integration: `libdwfl`, `libelf`, actual symtabs. Risk: assumptions are strongest for function symbols and ET_REL handling is explicitly special-cased. Study note: this is a dense example of symbol/address API interplay.

## `sources/elfutils/tests/early-offscn.c`
Purpose: minimal regression test for `gelf_offscn`, selecting a section by file offset. Important symbols: `gelf_offscn`, simple CLI usage. Dependencies/integration: `libelf`/`gelf`; risk is no validation beyond libelf returning a section. Study note: a tiny targeted reproducer.

## `sources/elfutils/tests/ecp.c`
Purpose: copies an ELF file by reconstructing EHDR, PHDRs, SHDRs, and section data via libelf. Important symbols: `gelf_newehdr`, `gelf_newphdr`, `elf_newscn`, `elf_newdata`, `ELF_F_LAYOUT`. Dependencies/integration: `libelf` write path and raw filesystem I/O. Risk: shallow data copy assumes source data lifetimes remain valid until `elf_update`. Study note: simpler predecessor to the more featureful `elfcopy.c`.

## `sources/elfutils/tests/elf-print-reloc-syms.c`
Purpose: prints the symbol or section names referenced by each relocation entry in `SHT_REL`/`SHT_RELA` sections. Important symbols: `print_reloc_symnames`, `gelf_getrel`, `gelf_getsymshndx`, SHN_XINDEX handling via `elf_scnshndx`, and STT_SECTION special handling. Dependencies/integration: `libelf`/`gelf`, valid relocation-linked symtabs. Risk: assumes one `Elf_Data` block per relocation/symbol section. Study note: useful for learning symbol resolution from relocation metadata.

## `sources/elfutils/tests/elfcopy.c`
Purpose: comprehensive ELF copier that can use read or mmap mode and optionally rewrite section offsets in reversed order while preserving layout where required. Important symbols/config: `setshstrndx`, `copy_elf`, `--mmap`, `--reverse-offs`, extended-index handling for `e_shstrndx`, PHDR copy, SHDR/data copy, and optional explicit `ELF_F_LAYOUT`. Dependencies/integration: `libelf`/`gelf` read-write APIs. Risk: offset-reversal logic intentionally perturbs layout and relies on detailed section invariants; this is stronger as a libelf stress test than as a generic copier.

## `sources/elfutils/tests/elfgetchdr.c`
Purpose: reports ELF compression headers for `SHF_COMPRESSED` sections and still recognizes legacy `.zdebug*` GNU-compressed sections. Important symbols: `gelf_getchdr`, `dwelf_scn_gnu_compressed_size`, section scan and naming. Dependencies/integration: `libelf`, `libdwelf`. Study note: complements `dwelfgnucompressed.c` by covering standard ELF compression too.

## `sources/elfutils/tests/elfgetzdata.c`
Purpose: exercises decompression-on-access for compressed sections across three object acquisition modes: normal read, libelf mmap, and caller-managed `elf_memory`. Important symbols/config: mode switch `read|mmap|mem`, explicit writable mmap for `elf_memory`, `elf_compress(scn, 0, 0)` and `elf_compress_gnu(scn, 0, 0)` as decompression requests. Dependencies/integration: `libelf`, `mmap`, compressed test files. Risk: the `mem` mode mutates mapped memory and depends on correct writable private mapping. Study note: this is about API behavior under different backing-storage models.

## `sources/elfutils/tests/elfputzdata.c`
Purpose: tests compression and decompression round-trips for eligible sections using both standard ELF and GNU formats. Important symbols/config: mode `elf|gnu`, forced compression fallback with `ELF_CHF_FORCE`, size/contents checks before and after recompression, and special recompression of the section-header string table. Dependencies/integration: `libelf` compression support and non-allocated, non-`SHT_NOBITS` sections. Risk: some expectations are deliberately size-sensitive and could surface compressor behavior changes. Study note: this is a strong round-trip integrity test.

## `sources/elfutils/tests/elfrdwrnop.c`
Purpose: opens an ELF file read-write and writes it back unchanged, mainly to test in-place no-op updates. Important symbols: `ELF_C_RDWR`, optional `ELF_F_LAYOUT` when PHDRs exist, `elf_update(ELF_C_WRITE)`. Dependencies/integration: `libelf` update path on existing files. Study note: narrow regression/stability harness.

## `sources/elfutils/tests/elfshphehdr.c`
Purpose: validates EHDR/SHDR/PHDR bookkeeping when creating new ELF files, with and without user-managed layout, for both 32-bit and 64-bit classes. Important symbols: `test`, `check`, `check_elf`, `gelf_newehdr`, `gelf_newphdr`, `elf_newscn`, and explicit `e_phoff/e_shoff` setup under `ELF_F_LAYOUT`. Dependencies/integration: `libelf` on `/dev/null` as output sink. Study note: this is a precise behavioral spec for header-count and offset auto-management.

## `sources/elfutils/tests/elfstrmerge.c`
Purpose: large utility/test that merges the section-header string table and symbol string table into one new string table, rewrites section/symbol/group/shndx references, and optionally replaces the input file atomically. Important symbols: `Dwelf_Strtab`, `newsecndx`, `new_data_buf`, extensive `fail_*` cleanup helpers, and logic for preserving layout when PHDRs exist. Dependencies/integration: `libelf`, `libdwelf`, `elf-knowledge.h`, filesystem rename/tempfile behavior. Risk: highest-complexity file in this subset; correctness depends on careful index remapping and on only one symtab using the targeted strtab. Study note: this is both a nontrivial ELF transformation example and a good place to study how special section-index cases are handled.

## `sources/elfutils/tests/elfstrtab.c`
Purpose: constructs a synthetic ELF string-table section, appends more strings across write/read cycles, and validates `elf_strptr` in read, write, and mmap modes. Important symbols: `add_string`, `check_orig_strings`, `check_strings`, class-dependent EHDR initialization, and `elf_fill('X')` to expose unterminated-string bugs. Dependencies/integration: `libelf` read/write update semantics. Study note: this is a focused test of string-table growth and visibility before and after disk writes.

## `sources/elfutils/tests/emptyfile.c`
Purpose: verifies that an empty newly created ELF file can later be reopened and have its first section added successfully. Important symbols: `add_string`, creation of `.strtab`, `e_shstrndx` update, and final name lookup through `elf_strptr`. Dependencies/integration: `libelf` create-then-reopen flow. Study note: regression coverage for the “empty ELF then add sections” path.

## `sources/elfutils/tests/eu_search_cfi.c`
Purpose: multithreaded stress test for `dwarf_next_cfi` over `.eh_frame`, `.debug_frame`, and `.zdebug_frame`. Important symbols: `handle_section`, `thread_work`, shared `ThreadData`, section decompression via `elf_compress{,_gnu}(...,0,0)`, and FDE->CIE verification. Dependencies/integration: `libelf`, `libdw`, `pthread`. Risk: all threads receive the same mutable `thread_data` object and may concurrently touch the same section/decompression state, so this is explicitly stressing thread-safety assumptions. Study note: useful if you are auditing concurrent read behavior in elfutils.

## `sources/elfutils/tests/eu_search_die.c`
Purpose: multithreaded version of DIE address round-trip validation, repeatedly traversing the same shared `Dwarf *`. Important symbols: global `dwarf`, `thread_work`, `check_die`, `check_dbg`. Dependencies/integration: `libdw`, `pthread`, same DIE-address APIs as `dwarf-die-addr-die.c`. Risk: shared-reader concurrency is the point being tested; output interleaving is expected. Study note: compare with the single-threaded counterpart to separate semantic vs concurrency coverage.

## `sources/elfutils/tests/eu_search_lines.c`
Purpose: multithreaded stress test for CU and line-table traversal on one shared `Dwarf *`. Important symbols: global `dbg`, per-thread loop over `dwarf_nextcu`, `dwarf_getsrclines`, `dwarf_line_file`, and verification that `dwarf_linesrc` and `dwarf_filesrc` agree. Dependencies/integration: `libdw`, `pthread`. Risk: repeated full traversal from each thread produces duplicated output and intentionally stresses concurrent reader behavior. Study note: good for understanding line-table API usage patterns.

## `sources/elfutils/tests/eu_search_macros.c`
Purpose: multithreaded macro-iteration stress test on a single CU offset. Important symbols: globals `dbg` and `cuoff`, `thread_work`, recursive `include`, and callback `mac` covering import/start-file/define cases. Dependencies/integration: `libdw`, `pthread`, CU offset supplied on the command line. Risk: concurrent recursive macro iteration on shared state is the core stress condition. Study note: this is the concurrency analogue of `dwarf-getmacros.c`.

## `sources/elfutils/tests/fillfile.c`
Purpose: regression test for modifying one section’s data in-place without corrupting neighboring sections or inter-section gaps. Important symbols/config: `.strtab` creation, four `.data*` sections with `sh_addralign = 128` to force gaps, `elf_flagelf(..., ELF_F_LAYOUT)`, and `elf_flagdata(..., ELF_F_DIRTY)`. Dependencies/integration: `libelf` read-write update path. Study note: the alignment-forced gaps are the main fixture detail.

## `sources/elfutils/tests/find-prologues.c`
Purpose: prints function entry PCs and `dwarf_entry_breakpoints` results, optionally filtered by shell-style patterns. Important symbols: `handle_function`, `fnmatch`, `dwarf_entrypc`, `dwarf_entry_breakpoints`, CU iteration through `dwfl_nextcu`. Dependencies/integration: `libdwfl`/`libdw`. Risk: skips inline functions and relies on debug info having entry breakpoint metadata. Study note: this is a consumer of prologue-analysis support rather than a producer of it.

## `sources/elfutils/tests/funcretval.c`
Purpose: inspects return-value location descriptions for functions using `dwfl_module_return_value_location`. Important symbols: `handle_function`, `fnmatch`, the `nlocops` triage, and the special-case check for `DW_TAG_unspecified_type` when zero ops are returned. Dependencies/integration: `libdwfl` + rich DWARF type info; paired with the `funcretval_test*` source fixtures. Study note: this bridges ABI classification to DWARF/type-driven libdwfl queries.

## `sources/elfutils/tests/funcretval_test++11.cxx`
Purpose: C++11 fixture providing lvalue-reference and rvalue-reference return types. Important symbols: `foo`, `bar`, `std::move(tmp)`. Dependencies/integration: compiled input for `funcretval.c` tests. Study note: this isolates C++ reference-return ABI/type handling.

## `sources/elfutils/tests/funcretval_test.c`
Purpose: large ABI fixture covering scalar, complex, vector, homogeneous floating-point aggregate, homogeneous vector aggregate, and mixed aggregate return types. Important symbols/config: many `fun_*` functions, optional `FLOAT128`, optional `AARCH64_BUG_1032854` exclusion, and deliberately broad type taxonomy. Dependencies/integration: input corpus for return-value-location testing across architectures. Risk: behavior is architecture-ABI dependent by design. Study note: this is the key specimen file for understanding the scope elfutils expects `dwfl_module_return_value_location` to handle.

## `sources/elfutils/tests/funcretval_test_struct.c`
Purpose: smaller fixture focused on common small-struct returns (`div_t`, `ldiv_t`, `point_t`, `dpoint_t`). Important symbols: noinline `div`, `ldiv`, `mkpt`, `dmkpt`, and `main` consuming returned structs so calls are preserved. Dependencies/integration: another targeted input for `funcretval.c`. Study note: this narrows attention to plain struct-return ABI cases without the complexity of vectors/HFAs.
