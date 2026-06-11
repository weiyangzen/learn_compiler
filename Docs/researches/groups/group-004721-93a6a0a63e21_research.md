## `sources/elfutils/src/unstrip.c`
- Purpose: implements `unstrip`, which recombines a stripped ELF with separate debug/symbol data, or lists module/build-id information through `libdwfl`.
- Important symbols: `parse_opt` enforces CLI mode split between explicit files and DWFL-discovered modules; `copy_elf` clones ELF structure; `copy_elided_sections` is the core merge path; `adjust_relocs`/`adjust_all_relocs` rewrite relocations after symbol-table rewriting; `find_alloc_sections_prelink` handles prelink-shifted layouts; `check_symtab_section_symbols` and `add_new_section_symbols` repair section-symbol coverage.
- Dependencies: heavy use of `libelf/gelf`, `libdwfl`, `libdwelf` string-table helpers, `libeu` error/xmalloc helpers, and GNU `argp`. The code assumes ELF layout knowledge, section-header rewriting, symbol remapping, and optional relocation of ET_REL via DWFL.
- Integration role: this is a high-risk ABI/tooling utility in elfutils; it sits between stripped binaries, debug companions, and DWFL module discovery, and must preserve program headers, section links, symbol indices, hash/version tables, and layout well enough for downstream debuggers/readers.
- Risks: many `/* XXX */` places skip `SHT_SYMTAB_SHNDX`/`SHN_XINDEX` companion-data handling; prelink repair is heuristic and special-cases `.bss/.dynbss`, `.plt`, REL vs RELA conversions; symbol dedup/remap correctness is critical because relocation/group/hash/versym tables are mutated in place; manual layout and in-place editing can be fragile if assumptions about offsets or dirty data are wrong.
- Study notes: read `copy_elided_sections` as the main algorithm, then the symbol-merge pipeline (`collect_symbols` → sort/dedup → rewrite symtab → adjust relocs). The DWFL path mostly wraps file selection and ET_REL relocation policy.

## `sources/elfutils/tests/Makefile.am`
- Purpose: automake manifest for the elfutils test suite, defining test binaries, shell-script tests, runtime environment, conditional feature gates, and link dependencies.
- Important configuration: `check_PROGRAMS` and `TESTS` are the authoritative inventories; `TESTS_RPATH`, `BIARCH`, `DEBUGINFOD`, `LZMA`, `HAVE_ZSTD`, sanitizers, and `GCOV` gate large chunks of behavior; `TESTS_ENVIRONMENT`/`installed_TESTS_ENVIRONMENT` export paths, locale, valgrind settings, and tool overrides.
- Dependencies: ties tests to in-tree `libelf`, `libdw`, `libasm`, `libebl`, `libeu`; special-case link lines exist for threaded tests, biarch child builds, and `system-elf-*` header-compatibility checks.
- Integration role: this file is the build/test topology for the entire subset. It decides which binaries exist, how they link, which scripts run, and which fixture archives/binaries are distributed in `EXTRA_DIST`.
- Risks: broad conditional logic means coverage differs sharply by platform and configure flags; RPATH/static-vs-shared linking can hide integration issues; the huge `EXTRA_DIST` list is brittle and easy to desynchronize from scripts.
- Study notes: for any test source here, check its `*_LDADD`, whether it is in `TESTS`, and whether scripts rather than binaries carry the real assertions.

## `sources/elfutils/tests/addrcfi.c`
- Purpose: CLI test tool for CFI lookup at given PCs, printing `.eh_frame` and `.debug_frame` interpretations plus per-register unwind rules.
- Important symbols: `handle_cfi` calls `dwarf_cfi_addrframe`, `dwarf_frame_info`, `dwarf_frame_cfa`; `print_register` uses `dwarf_frame_register`; `op_name` maps DWARF ops via `known-dwarf.h`.
- Dependencies: `dwfl_standard_argp`, `dwfl_module_eh_cfi`, `dwfl_module_dwarf_cfi`, `dwfl_module_register_names`, `libdw` frame APIs.
- Integration role: validates unwind-expression decoding and backend register naming, useful when changing CFI parsing or architecture register metadata.
- Risks: output is diagnostic-text oriented, so tests consuming it are sensitive to formatting; assumes modules/addresses resolve cleanly and frees `Dwarf_Frame *` returned through these APIs.
- Study notes: compare `.eh_frame` vs `.debug_frame` behavior; `bias` handling matters because addresses are reported in process/module coordinates while libdw frame APIs use unbiased PCs.

## `sources/elfutils/tests/addrscopes.c`
- Purpose: exercises `dwarf_getscopes` by resolving scopes and visible variables for input addresses.
- Important symbols: `handle_address` uses `dwfl_addrdie` plus `dwarf_getscopes`; `print_vars` walks children and `DW_AT_abstract_origin`; `paddr` annotates ranges with source lines via `dwfl_getsrc`/`dwfl_lineinfo`.
- Dependencies: `libdwfl` for address-to-CU/line mapping and `libdw` DIE traversal.
- Integration role: tests lexical-scope reconstruction, abstract-origin propagation, and address-range reporting for debugging features like variable visibility.
- Risks: exits hard on lookup failures; only prints top-level variable/parameter children and abstract-origin children, so it is not a full semantic dump.
- Study notes: the stack of scopes is printed from outer to inner after reversing the returned array order; pay attention to `cubias` adjustments.

## `sources/elfutils/tests/addsections.c`
- Purpose: mutates an existing ELF by appending many sections and a replacement `.shstrtab`, specifically stressing section-count and `e_shstrndx` overflow handling.
- Important symbols: `setshstrndx` explicitly uses `SHN_XINDEX` and section-zero `sh_link` when `shstrndx >= SHN_LORESERVE`; `add_sections` clones the old shstrtab, renames the original to `.old_shstrtab`, then appends `.extra` sections plus a new `.shstrtab`.
- Dependencies: raw `libelf/gelf` section/data creation and writeback, optional `ELF_C_RDWR_MMAP`.
- Integration role: regression tool for large-section-count behavior and shstrtab index encoding, relevant to ABI/tool correctness around extended section numbering.
- Risks: reuses a single data buffer for all extra sections; uses `atoi`/`atol` without validation; mutates files in place and assumes current shstrtab contents are contiguous and trustworthy.
- Study notes: this is a focused reproducer for section-index edge cases, not a general section editor.

## `sources/elfutils/tests/aggregate_size.c`
- Purpose: prints `dwarf_aggregate_size` for top-level `DW_TAG_variable` DIEs in each CU discovered through DWFL.
- Important symbols: `print_var_type_size` resolves `DW_AT_type` then calls `dwarf_aggregate_size`; `main` iterates CUs with `dwfl_nextcu`.
- Dependencies: `libdw` type-size logic and `dwfl_standard_argp`.
- Integration role: narrow regression test for aggregate-size computation over real CU traversal.
- Risks: only scans sibling DIEs directly under each CU child; if `dwarf_child` fails or non-variable nesting matters, coverage is shallow; missing explicit `return` in `main` relies on C implicit zero.
- Study notes: useful when touching type-size logic for arrays/structs/unions but not a full type walker.

## `sources/elfutils/tests/all-dwarf-ranges.c`
- Purpose: recursively walks DIE trees and prints every DIE with ranges returned by `dwarf_ranges`.
- Important symbols: `ranges_die` probes `dwarf_ranges(die, 0, ...)` to detect presence, then iterates using returned offsets; `walk_tree` recursively traverses children/siblings; `main` iterates units with `dwarf_get_units`.
- Dependencies: direct `libdw` file API (`dwarf_begin`, `dwarf_get_units`, DIE traversal), no DWFL.
- Integration role: coverage for split/skeleton unit selection and multi-range decoding across all DIEs in a file.
- Risks: minimal error recovery; chooses `subdie` for skeleton units, so interpretation depends on libdw’s split-unit semantics.
- Study notes: the initial `dwarf_ranges(...,0,...)` is both a presence check and the seed for iteration semantics.

## `sources/elfutils/tests/alldts.c`
- Purpose: synthesizes a tiny ELF executable whose `.dynamic` section enumerates nearly all `DT_*` tags, for consumers like `readelf`/`elflint`.
- Important symbols: `dtflags[]` is the payload definition; uses `Dwelf_Strtab` to build `.dynamic` and `.shstrtab`; manually sets ELF/program headers and `.dynamic` virtual address/segment.
- Dependencies: `libelf`, `gelf`, `libdwelf` string-table utilities, `system.h`.
- Integration role: a fixture generator that stress-tests dynamic-tag decoding and printing across many tag values.
- Risks: header fields are intentionally synthetic/non-realistic (`e_ident[0]=42`, tiny sizes), so this is a format exerciser more than a valid loader-ready binary; manual program-header setup is easy to break.
- Study notes: good example of using `dwelf_strtab_finalize` with manually controlled `elf_update(ELF_C_NULL)` before final phdr patch-up.

## `sources/elfutils/tests/allfcts.c`
- Purpose: iterates all function DIEs in each CU and prints `decl_file:decl_line:name`.
- Important symbols: `cb` is the `dwarf_getfuncs` callback; `setup_alt` wires in GNU debugaltlink alternate debug info via `dwelf_dwarf_gnu_debugaltlink`, `dwarf_begin`, `dwarf_setalt`.
- Dependencies: direct `libdw` and `libdwelf`, plus `elf_cntl(..., ELF_C_FDREAD)` to detach alt-file lifetime from the FD.
- Integration role: tests function enumeration and alternate-debug-file plumbing.
- Risks: callback returns `DWARF_CB_ABORT` intentionally, so caller must loop with returned offset; output quality depends on declaration attributes existing.
- Study notes: the alt-debug path is the interesting part here; the function iteration itself is straightforward.

## `sources/elfutils/tests/allregs.c`
- Purpose: prints all backend-known register names/types or resolves specific register numbers supplied on the command line.
- Important symbols: `first_module` selects the first real module; `one_register` collects register metadata; `compare` sorts integer registers first, then by set/name; `match_register` prints one requested register.
- Dependencies: `dwfl_module_register_names`, backend register metadata, `known-dwarf.h` encoding-name tables.
- Integration role: backend/architecture test for register naming tables exposed through DWFL.
- Risks: uses `atoi` without validation; assumes register numbers are dense enough for realloc-by-index; output ordering is partly policy-driven (`integer` set forced first).
- Study notes: this exercises backend metadata, not unwind state; failures here often point to per-architecture backend tables.

## `sources/elfutils/tests/ar-extract-ar.c`
- Purpose: recursively prints symbol index names and member headers for an archive, including nested archives.
- Important symbols: `ar_extract` checks `elf_getarsym` count (`narsym == 4` expected here), prints symbols, then iterates archive members with `elf_begin(-1, cmd, elf)` and recurses on `ELF_K_AR` members.
- Dependencies: `libelf/gelf`, `system.h`.
- Integration role: regression test for archive extraction APIs, nested archive traversal, and archive-symbol-table handling.
- Risks: hard-coded `narsym == 4` makes it fixture-specific; exits on any deviation instead of supporting arbitrary archives.
- Study notes: note use of `elf_begin(-1, ..., parent)` for nested members rather than reopening by FD/offset.

## `sources/elfutils/tests/arextract.c`
- Purpose: extracts a named archive member to an output file and verifies each sub-`Elf` has distinct `Elf_Arhdr` storage.
- Important symbols: global `hdr_list` records `(subelf, arhdr)` pairs; extraction uses `elf_getbase(subelf)` plus `pread`/`write`; post-extraction validation checks `ar_name`/`ar_rawname` uniqueness across cached headers.
- Dependencies: `libelf`, raw FD I/O, `system.h`.
- Integration role: tests archive random access and a subtle lifetime/aliasing property of per-member `Elf_Arhdr` objects.
- Risks: leaks/cleanup are only handled on the success path; once the named member is found it exits immediately after verification; uses archive member size from header directly.
- Study notes: the most interesting assertion is not extraction itself, but that libelf returns per-member header objects instead of a shared mutable buffer.

## `sources/elfutils/tests/arls.c`
- Purpose: lists archive member metadata similarly to `ar t/v`, using `libelf`.
- Important symbols: `handle` opens archive via `ELF_C_READ_MMAP`, loops members with `elf_begin`/`elf_next`, prints `elf_getaroff` and `Elf_Arhdr` fields.
- Dependencies: `libelf`, `<ar.h>`.
- Integration role: simple archive-reader sanity test and demo of mmap-backed archive iteration.
- Risks: `main` has a bug-like loop using `argv[1]` instead of `argv[i]`, so multiple filenames would repeat the first argument only.
- Study notes: good minimal example of `elf_getaroff` and archive-header field access.

## `sources/elfutils/tests/arsymtest.c`
- Purpose: dumps archive symbol-table mappings as `symbol in member`.
- Important symbols: `elf_getarsym` returns the index; for each symbol, `elf_rand` seeks to `as_off`, then `elf_begin` + `elf_getarhdr` identify the member.
- Dependencies: `libelf`, stdio output file handling.
- Integration role: tests archive symbol index correctness and `elf_rand` random-access behavior.
- Risks: iterates symbols in reverse because of decrementing `narsym`; fixture consumers need to expect that order. Minimal validation beyond API success.
- Study notes: this is the archive-index companion to `arextract.c`.

## `sources/elfutils/tests/asm-tst1.c`
- Purpose: verifies basic assembler-context output for two empty sections and `.shstrtab`.
- Important symbols: uses `asm_begin`, `asm_newscn`, `asm_align`, `asm_end`; compares produced ELF header against `expected_ehdr` and validates section metadata by reading the file back with `libelf`.
- Dependencies: `libasm`, backend opened via `ebl_openbackend_machine(EM_386)`, `libelf`.
- Integration role: foundational smoke test for object creation, alignment, and section naming.
- Risks: exact-offset assertions make it sensitive to assembler layout changes; only checks a very small 32-bit i386 case.
- Study notes: read alongside later `asm-tst*` files as the baseline for assembler API behavior.

## `sources/elfutils/tests/asm-tst2.c`
- Purpose: tests subsections and string insertion order/packing within a single `.data` section.
- Important symbols: `asm_newsubscn`, `asm_addstrz`, and explicit offset/size checks against the merged data-section contents.
- Dependencies: same `libasm`/`ebl`/`libelf` stack as `asm-tst1`.
- Integration role: validates subsection concatenation semantics and output layout.
- Risks: exact expected offsets assume a particular concatenation order and alignment strategy.
- Study notes: `scn1` and `scn2` end up in one ELF section; this test is about assembler-internal subsection scheduling, not multiple ELF sections.

## `sources/elfutils/tests/asm-tst3.c`
- Purpose: extends subsection testing to symbol-table generation and symbol attributes.
- Important symbols: `asm_newsym` with global/weak/local bindings, `asm_addstrz`, and post-build verification of `.strtab`/`.symtab` entries via `gelf_getsym`.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: tests symbol emission, symbol/string-table creation, local/global ordering, and section association.
- Risks: comments acknowledge symbol order can depend on hash-table organization, but the test still assumes a specific final mapping for most entries.
- Study notes: the expected `.symtab` contents reveal libasm’s symbol-order policy: locals before globals, all tied to section 1.

## `sources/elfutils/tests/asm-tst4.c`
- Purpose: stress-tests libasm with 66,000 sections, specifically extended section numbering.
- Important symbols: loop creates unique `.data.N` sections with one `uint32_t` each; after `asm_end`, runs `../src/elflint -q` on the result.
- Dependencies: `libasm`, `libelf`, external `elflint` binary, `system()`.
- Integration role: large-scale regression for SHN overflow and section-table correctness.
- Risks: depends on external executable availability and shell execution; no direct structural assertions beyond `elflint`.
- Study notes: this is primarily a scale/format-integrity test, not an API-shape test.

## `sources/elfutils/tests/asm-tst5.c`
- Purpose: like `asm-tst4`, but with 66,000 global symbols, stressing symbol-table scaling alongside large section counts.
- Important symbols: per-section `asm_newsym` plus `asm_adduint32`; final validation again delegated to `elflint`.
- Dependencies: `libasm`, `elflint`, `system.h`.
- Integration role: tests combined pressure on section numbering, symbol tables, and name tables.
- Risks: same external-tool dependence as `asm-tst4`; failures will be coarse-grained unless reproduced with deeper inspection.
- Study notes: useful when touching libasm symbol-index handling or section/symbol table growth logic.

## `sources/elfutils/tests/asm-tst6.c`
- Purpose: stress-tests section-group creation at scale (22,000 groups), each with data and debug-like sections plus a signature symbol.
- Important symbols: `asm_newscngrp`, `asm_newscn_ingrp`, `asm_scngrp_newsignature`, `asm_newsym`.
- Dependencies: `libasm`, `elflint`, i386 backend.
- Integration role: regression coverage for COMDAT/group machinery, signature symbols, and grouped section emission.
- Risks: again relies on `elflint` as the oracle; large generated objects may be slow/heavy.
- Study notes: the two-section-per-group pattern is deliberate: one allocated `.data`, one unallocated `.stab`.

## `sources/elfutils/tests/asm-tst7.c`
- Purpose: verifies common-symbol emission.
- Important symbols: `asm_newcomsym("commsym", 4, 16)` should produce one symbol with `st_shndx == SHN_COMMON`, size 4, alignment encoded in `st_value == 16`.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: focused ABI check for common-symbol semantics in libasm output.
- Risks: traverses sections until it finds `SHT_SYMTAB`; assumes exactly one non-null symbol.
- Study notes: a compact test for one ELF convention that is easy to regress when refactoring symbol emission.

## `sources/elfutils/tests/asm-tst8.c`
- Purpose: verifies absolute-symbol emission, especially `STT_FILE` with `SHN_ABS`.
- Important symbols: `asm_newabssym(..., 0xfeedbeef, STT_FILE, STB_LOCAL)` and post-build symbol-table checks for section index, value, size, and type.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: covers another specialized symbol form distinct from common and section-backed symbols.
- Risks: same single-symbol assumptions as `asm-tst7`; message text incorrectly says “expected common symbol” even though it is checking absolute symbols.
- Study notes: good place to confirm how libasm treats absolute/file symbols versus normal section symbols.

## `sources/elfutils/tests/asm-tst9.c`
- Purpose: validates ULEB128/SLEB128 emission bytes produced by libasm.
- Important symbols: `input[]`, `expecteddata[]`, `asm_adduleb128`, `asm_addsleb128`, and exact content comparison of the `.data` section.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: byte-accurate encoding regression test for DWARF-style integer encodings.
- Risks: extremely exact about layout and bytes; any intended encoding-policy change will break it loudly.
- Study notes: one of the better low-level tests in the set because it checks final bytes, not just metadata.

## `sources/elfutils/tests/attr-integrate-skel.c`
- Purpose: tests integrated attribute lookup on skeleton/split DWARF units.
- Important symbols: loops `dwarf_get_units`, identifies `DW_UT_skeleton`, then checks `dwarf_attr_integrate`/`dwarf_hasattr_integrate` for `DW_AT_*_base`, `low_pc`, `high_pc`, and `ranges`.
- Dependencies: `libdw` split-DWARF APIs.
- Integration role: regression coverage for “integrated” attribute resolution across skeleton and split-unit boundaries.
- Risks: prints diagnostics rather than asserting every condition; returns `-1` on missing units/debug usability.
- Study notes: the core invariant is that some attributes are absent on the split DIE itself but become visible through integration.

## `sources/elfutils/tests/backtrace-child.c`
- Purpose: helper executable for live/core backtrace tests; creates controlled thread/signal/ptrace/core-dump scenarios to exercise unwinding edge cases.
- Important symbols: `sigusr2`, `stdarg`, `backtracegen`, `start`; flags `--ptraceme` and `--gencore`; `NOINLINE_NOCLONE`/`NORETURN` attributes preserve stack shape; optional but disabled `RAISE_JMP_PATCHING`.
- Dependencies: Linux-only path uses `pthread`, `ptrace`, signals, abort/core behavior.
- Integration role: generates tricky unwind states for higher-level `backtrace` test drivers and shell harnesses.
- Risks: architecture/ABI sensitive by design; comments note prior fragility around `raise()` CFA differences; relies on optimization suppression to preserve testable frames.
- Study notes: this file is a fixture generator, not the unwinder itself. Read it together with `backtrace-subr.sh` and the parent backtrace tests.

## `sources/elfutils/tests/backtrace-data.c`
- Purpose: tests unwinding through a custom `Dwfl_Thread_Callbacks` implementation rather than the stock Linux proc attach path.
- Important symbols: `memory_read` via `PTRACE_PEEKDATA`, `maps_lookup`/`report_module` for ad hoc module discovery, `set_initial_registers` for x86_64 register seeding, `callbacks` table, `frame_callback`/`thread_callback`.
- Dependencies: x86_64 Linux only, `ptrace`, `/proc/<pid>/maps`, `libdwfl` thread/frame APIs.
- Integration role: validates that DWFL can unwind correctly when the caller supplies thread-state callbacks, which matters for embedders/debuggers using custom transports.
- Risks: architecture hard-coded (`user_regs_struct` → DWARF regs 0..16); module reporting intentionally violates the documented report-begin/report-end phase discipline, relying on current implementation tolerance.
- Study notes: the custom callback vector is the point; compare with standard proc-based tests to see what minimal services the unwinder actually requires.

## `sources/elfutils/tests/backtrace-dwarf.c`
- Purpose: tests unwinding through complicated DWARF expressions by attaching to a traced child running `cleanup-13.c`.
- Important symbols: `report_pid` and `pid_to_dwfl` establish a DWFL process view; `frame_callback` prints PCs/symbols and exits successfully once `main` is found; `main` forks, waits for child `SIGABRT`, then unwinds it.
- Dependencies: Linux-only `ptrace`/`waitpid` plus `dwfl_linux_proc_report` and `dwfl_linux_proc_attach`.
- Integration role: end-to-end unwinder regression for process attach and DWARF-expression handling, using a nontrivial child workload from included source.
- Risks: success criterion is “eventually find `main`”, so it is broad rather than exhaustive; depends on signal-stop behavior and symbol resolution.
- Study notes: inclusion of `cleanup-13.c` via macro-renamed `main` shows this test is piggybacking on another generated control-flow shape.

## `sources/elfutils/tests/backtrace-subr.sh`
- Purpose: shared shell helpers for backtrace-related tests, encapsulating common validation and core/live execution flows.
- Important symbols/config: `check_main`, `check_gsignal`, `check_backtracegen`, `check_err`, `check_native`, `check_native_core`, `check_core`; uses `test-subr.sh`, `testrun`, lock file `core-dump-backtrace.lock`, optional `coredumpctl`, and manipulates `VALGRIND_CMD`.
- Dependencies: test harness environment from `Makefile.am`, shell tools (`grep`, `flock`, `sed`, `coredumpctl`), compiled `backtrace` and `backtrace-child` programs.
- Integration role: this is the real assertion layer for several backtrace binaries. It normalizes unsupported-arch handling, validates symbol quality (`raise` vs `gsignal`), and serializes core-dump generation.
- Risks: output-pattern based and environment-sensitive; core collection varies across systems/containers; some errors are intentionally whitelisted as OS/debuginfo limitations.
- Study notes: read this before interpreting backtrace test sources, because many pass/fail conditions live here rather than in C code.
