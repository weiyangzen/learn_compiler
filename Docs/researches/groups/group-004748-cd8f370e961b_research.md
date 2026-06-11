## `sources/libabigail/tests/test-diff-suppr.cc`
- Purpose: black-box regression harness for `abidiff` suppression behavior. `InOutSpec in_out_specs[]` is a large fixture matrix covering type, typedef, struct, function, variable, SONAME, alias, leaf-change, non-reachable-type, ABI XML, and bug-regression scenarios.
- Important symbols/config: `test_task::perform()` builds an `abidiff` command from `get_build_dir()/tools/abidiff`, appends `spec.abidiff_options`, optional `--suppressions`, optional `--hd1/--hd2`, redirects output to `out_report_path`, checks exit bits via `abidiff_status_has_error`, then `diff -u`s against the reference report. `main()` supports `--no-parallel`, sizes the worker queue from `abigail::workers::get_number_of_threads()`, and rejects duplicate output paths before scheduling.
- Dependencies/integration/risks/study notes: depends on `abg-workers`, `abg-tools-utils`, and `test-utils`; it validates the CLI surface rather than internal APIs. Visible risks are shell command construction without quoting, high brittleness from the giant inline fixture table, and suspicious fixture data that is worth double-checking during study (`libtest23...v1.so ` has a trailing space; several `test20` “suppression” entries point at `...report-*.txt` paths, not obviously suppression specs).

## `sources/libabigail/tests/test-diff2.cc`
- Purpose: interactive driver for algorithms in `abg-diff-utils.{h,cc}`; it is closer to a developer sandbox than an automated assertion-heavy test.
- Important symbols/config: `options` captures simple flags (`--seslen`, `--reverse`, `--middle-snake`, `--lcs`, `--ses`) and two positional strings. `main()` dispatches to `ses_len`, `compute_middle_snake`, `compute_lcs`, or `compute_ses`/`display_edit_script`.
- Dependencies/integration/risks/study notes: depends only on `abg-diff-utils.h`. Parsing is intentionally minimal: unknown options just force help, and multiple action flags are not rejected, so behavior is precedence-based (`ses_len` wins over the rest).

## `sources/libabigail/tests/test-dot.cc`
- Purpose: tiny sample program that exercises DOT visualization generation via `abg-viz-dot.h`.
- Important symbols/config: constructs `dot`, `parent_node`, and `child_node` objects for small inheritance/layout examples (`sa-base`, `sa-A`, `sa-B`, `sa-D1`) and emits graphs through `start()`, `add_parent()`, `add_child_to_node()`, `finish()`.
- Dependencies/integration/risks/study notes: no assertions or file comparisons are visible; its value is compile/runtime smoke coverage for the DOT API and as a usage example for the visualization layer.

## `sources/libabigail/tests/test-elf-helpers.cc`
- Purpose: nominal test translation unit for ELF-helper coverage.
- Important symbols/config: only includes Catch (`lib/catch.hpp`) and `abg-elf-helpers.h`.
- Dependencies/integration/risks/study notes: no `TEST_CASE` is visible here, so the visible coverage is compile-time inclusion/link participation only. If failures exist, they must come from code outside this snippet.

## `sources/libabigail/tests/test-ini.cc`
- Purpose: regression harness for `abinilint`; it runs the tool on `.abignore`/INI-like inputs and diffs stdout against checked-in expected outputs.
- Important symbols/config: `InOutSpec` stores input file, expected output, destination output, and extra CLI options. `main()` resolves source/build roots using helpers from `test-utils`, ensures output directories exist, runs `tools/abinilint`, treats tool exit bits via `abidiff_status_has_error`, then `diff -u`s results and updates pass/fail counters with `emit_test_status_and_update_counters`.
- Dependencies/integration/risks/study notes: integration is pure CLI-level. Risks are the same shell-string/redirect fragility seen elsewhere and the reuse of `abidiff_status` semantics for a different tool interface.

## `sources/libabigail/tests/test-ir-walker.cc`
- Purpose: example/test of ABI IR traversal using the visitor interface.
- Important symbols/config: `name_printing_visitor : ir_node_visitor` implements `visit_begin/visit_end` for `namespace_decl`, `class_decl`, `function_decl`, and `var_decl`; it tracks indentation in `level_` and disables revisiting already seen type nodes with `allow_visiting_already_visited_type_node(false)`. `main()` loads a corpus with `dwarf::read_corpus_from_elf(..., load_all_type=false, ...)` and traverses all translation units.
- Dependencies/integration/risks/study notes: demonstrates the IR walking contract and pretty-printer APIs. There are no assertions; success is “can read and traverse.” It returns success on missing argv input, so it is usable as an opt-in demo binary.

## `sources/libabigail/tests/test-kmi-whitelist.cc`
- Purpose: Catch-based unit tests for converting kernel ABI whitelist files into suppression specs.
- Important symbols/config: file-scope paths point into `tests/data/test-kmi-whitelist/`. `test_suppressions_are_consistent()` asserts that generated suppressions always come as one function suppression plus one variable suppression with matching label/mode and a specific `symbol_name_not_regex_str()`. Test cases cover empty input, duplicates, multiple files, and multi-section whitelist files.
- Dependencies/integration/risks/study notes: depends on `gen_suppr_spec_from_kernel_abi_whitelists` from `abg-tools-utils` and suppression RTTI helpers from `abg-suppression`. The tests are intentionally structural: they verify generated regex composition and consistency, not downstream application of those suppressions.

## `sources/libabigail/tests/test-lookup-syms.cc`
- Purpose: CLI regression harness for the `abisym` symbol lookup tool.
- Important symbols/config: `InOutSpec` captures ELF input, symbol query, options (e.g. `--demangle`, `--no-absolute-path`), reference report, and output report. `main()` builds `tools/abisym` commands, redirects stdout to build outputs, and diffs against reference files while updating test counters.
- Dependencies/integration/risks/study notes: integration is black-box tool testing. Unlike `test-diff-suppr.cc`, this harness does not guard output-path uniqueness; two specs intentionally reuse some output/reference names, so safe execution depends on the loop staying sequential.

## `sources/libabigail/tests/test-read-btf.cc`
- Purpose: BTF reader tests that round-trip ELF+BTF inputs into ABI XML and compare with checked-in reference XML.
- Important symbols/config: local `in_out_specs[]` names BTF fixtures and selects `SEQUENCE_TYPE_ID_STYLE`. `test_task_btf` derives from shared `read_common::test_task`; `perform()` uses `btf::create_reader`, reads a corpus, normalizes `corp->set_path(spec.in_elf_path)` and clears architecture, serializes to XML, runs `abidw --abidiff --btf`, then diffs the generated XML.
- Dependencies/integration/risks/study notes: most harness mechanics come from `test-read-common.{h,cc}`; this file supplies only BTF-specific reader creation and `--btf` self-checking. The design validates both direct library reading and CLI self-comparison.

## `sources/libabigail/tests/test-read-common.cc`
- Purpose: shared implementation for CTF/BTF/DWARF reader tests.
- Important symbols/config: `test_task::serialize_corpus()` writes a `corpus_sptr` using `xml_writer::create_write_context`, `set_type_id_style`, `set_write_undefined_symbols(false)`, and `write_corpus`. `run_abidw()` executes `tools/abidw --abidiff` against the original ELF, optionally adding `--headers-dir ... --drop-private-types` and `spec.options`. `run_diff()` compares generated XML to reference XML. `run_tests()` builds a worker queue, schedules tasks through a callback, waits, and reports stored `error_message`s.
- Dependencies/integration/risks/study notes: central dependency hub for `abg-workers`, XML writer APIs, and `test-utils`. Visible rough edges: `serialize_corpus()` reports “failed to read” when it actually failed to open an output file; help parsing accepts `"--h"` instead of `"-h"`; several types (`vector`, `ostream`) rely on transitive namespace imports, which makes the code less self-contained.

## `sources/libabigail/tests/test-read-common.h`
- Purpose: shared test harness declarations for reader-based tests.
- Important symbols/config: `InOutSpec` standardizes ELF input, suppression path, public-header path, `type_id_style_kind`, reference ABI XML, generated ABI XML, and extra options. `test_task` holds resolved absolute paths plus helper setters (`set_in_elf_path`, `set_in_suppr_spec_path`, `set_in_public_headers_path`, `set_in_options`, `set_out_abi_path`, `set_in_abi_path`) and declares `serialize_corpus`, `run_abidw`, `run_diff`. `options` currently only models parallelism and an invalid-option string.
- Dependencies/integration/risks/study notes: this header is the abstraction layer used by `test-read-{btf,ctf,dwarf}.cc`. One study point is behavior around `set_out_abi_path()`: it returns `false` when no output path is specified, so callers must distinguish “no output expected” from “setup failed.”

## `sources/libabigail/tests/test-read-ctf.cc`
- Purpose: CTF reader regression suite, parallelized through `read_common`.
- Important symbols/config: `in_out_specs[]` covers many fixture types: plain binaries, shared libs, enums, ambiguous structs, conflicting type symbols, callbacks, arrays, Linux modules, aliasing, fallback behavior, bitfields, and header-filtered cases. `test_task_ctf::perform()` uses `ctf::create_reader`, disables undefined-interface loading with `rdr->options().load_undefined_interfaces = false`, normalizes corpus metadata, serializes, self-checks through `run_abidw()`, then diffs.
- Dependencies/integration/risks/study notes: depends on `abg-ctf-reader` plus the shared read harness. The inline fixture table is the real coverage surface; reading it is the fastest way to understand supported CTF edge cases and fallback expectations.

## `sources/libabigail/tests/test-read-dwarf.cc`
- Purpose: DWARF reader regression suite covering a very broad matrix of ELF, compressed inputs, suppressions, aliases, private-type dropping, bug regressions, fallback, and macro-guarded platform cases.
- Important symbols/config: `in_out_specs[]` is the coverage map. `test_task_dwarf::perform()` differs from BTF/CTF tests: it does not use the reader API directly, but shells out to `tools/abidw` with `--no-parameter-names --no-architecture --no-load-undefined-interfaces --type-id-style ... --no-corpus-path`, optional `--suppr`, optional header filtering, and optional extra reader options, then calls `run_abidw()` and `run_diff()`.
- Dependencies/integration/risks/study notes: this is more of an end-to-end CLI consistency suite than a unit test of `abg-dwarf-reader`. Visible risk: cases with `NULL` `in_abi_path`/`out_abi_path` return early via `set_out_abi_path()` before any command is run, so the “bogus binary” entries shown here do not obviously exercise failure handling inside this function.

## `sources/libabigail/tests/test-read-write.cc`
- Purpose: ABI XML round-trip/regression harness driven by `abilint`.
- Important symbols/config: `InOutSpec` maps input XML, optional suppression spec, reference output, and generated output. `test_task::perform()` resolves paths, validates existence with `check_file`, guesses input type with `guess_file_type`, optionally adds `--suppr` to `tools/abilint`, writes output, then diffs against the reference file.
- Dependencies/integration/risks/study notes: it validates the XML reader/writer path indirectly through `abilint`. Some locals (`environment_sptr env`, `translation_unit_sptr tu`, `corpus_sptr corpus`) are unused in the visible body, suggesting harness evolution. On failure, `main()` may rerun the stored diff command to dump context, so failure output is intentionally noisy but developer-friendly.

## `sources/libabigail/tests/test-svg.cc`
- Purpose: sample/smoke program for SVG visualization generation.
- Important symbols/config: repeatedly constructs `svg` objects and `row` descriptors with style tags like `primary_row_sty`, `base_row_sty`, `member_row_sty`, and `implementation_row_sty`, then emits layouts for many inheritance/storage examples (`sa-A`, `sa-D2v`, `sa-Dd5`, etc.).
- Dependencies/integration/risks/study notes: like `test-dot.cc`, this is mostly API exercise and documentation by example. The interesting study material is the row metadata model: offset, size, and alignment are encoded directly in emitted rows.

## `sources/libabigail/tests/test-symtab-reader.cc`
- Purpose: nominal test translation unit for symbol-table reader coverage.
- Important symbols/config: only includes Catch and `abg-symtab-reader.h`.
- Dependencies/integration/risks/study notes: no visible `TEST_CASE`s; as shown, the file contributes compile/include coverage rather than behavior checks.

## `sources/libabigail/tests/test-symtab.cc`
- Purpose: Catch-based unit/integration tests for corpus symbol tables, alias handling, kernel exports, CRCs, and whitelist-generated suppressions.
- Important symbols/config: `read_corpus()` always creates a DWARF reader with `load_all_type=true` and `linux_kernel_mode=true`, optionally adds suppressions generated from whitelist files, and returns `fe_iface::status`. `assert_symbol_count()` centralizes expectations for exported and undefined function/variable symbol maps. Test cases cover empty/no-debug binaries, simple exports/imports, whitelist filtering, aliases, kernel module exports across several versions, and CRC-bearing kernel symtabs.
- Dependencies/integration/risks/study notes: depends on `abg-corpus`, `abg-dwarf-reader`, whitelist generation, and Catch. There is a visible bug in `assert_symbol_count()`: the condition blocks for undefined functions/variables are swapped, so the helper is brittle when only one undefined-symbol count is meant to be asserted.

## `sources/libabigail/tests/test-tools-utils.cc`
- Purpose: direct assertion-based unit test for `abigail::tools_utils::decl_names_equal`.
- Important symbols/config: `main()` is a sequence of `ABG_ASSERT` checks exercising exact matches, mismatches, anonymous struct/union/enum numbering normalization, nested anonymous scopes, and false positives that must stay false.
- Dependencies/integration/risks/study notes: this is a classic low-level invariant test. It is valuable for studying the repository’s naming canonicalization rules because the input strings encode the expected equivalence semantics explicitly.

## `sources/libabigail/tests/test-types-stability.cc`
- Purpose: end-to-end IR stability test. It asserts that ELF/DWARF -> IR -> ABI XML -> IR round-tripping does not introduce semantic diffs.
- Important symbols/config: `elf_paths[]` lists the regression corpus. `test_task::perform()` shells out to `tools/abidw --abidiff`, once normally and once with `--no-write-default-sizes`; `main()` schedules both variants per input through the worker queue.
- Dependencies/integration/risks/study notes: integration is entirely via the `abidw` CLI. The test is intentionally coarse-grained: any non-zero exit becomes an “IR stability issue.” As with other shell-based harnesses, arguments are concatenated without quoting.

## `sources/libabigail/tests/test-utils.cc`
- Purpose: shared runtime helpers for tests.
- Important symbols/config: `get_src_dir()` and `get_build_dir()` expose compile-time macros `ABIGAIL_SRC_DIR` / `ABIGAIL_BUILD_DIR` through thread-local static pointers. `emit_test_status_and_update_counters()` prints failures plus the exact command, and `emit_test_summary()` prints colored SUCCESS/FAILURE totals.
- Dependencies/integration/risks/study notes: almost every shell-based test harness depends on this file for path roots and result formatting. The use of `__thread` is a small portability detail worth noting when studying cross-platform behavior.

## `sources/libabigail/tests/test-utils.h`
- Purpose: declarations and terminal-color constants shared across tests.
- Important symbols/config: pulls in `config.h`, declares `get_src_dir()`, `get_build_dir()`, `emit_test_status_and_update_counters()`, and `emit_test_summary()`, and defines ANSI color macros used in summaries.
- Dependencies/integration/risks/study notes: this header is the lightweight glue between generated build configuration and the test harness layer.

## `sources/libabigail/tests/update-test-output.py`
- Purpose: developer helper that turns unified diff output from failing test runs into `cp <generated> <reference>` commands for updating checked-in expectations.
- Important symbols/config: `main()` parses only `-h/--help`; `process()` looks for `---` and `+++` diff headers with regexes and prints `cp source dest` when it finds a pair.
- Dependencies/integration/risks/study notes: it assumes GNU-style `diff -u` header formatting with tab-separated timestamps (`\t` in the regex). If the diff producer omits timestamps or formats headers differently, the script will miss updates.

## `sources/libabigail/tools/Makefile.am`
- Purpose: Automake manifest for tool binaries and helper scripts.
- Important symbols/config: installs `abidiff`, `abilint`, `abidw`, `abicompat`, `abipkgdiff`, and `kmidiff`; builds `abisym` and `abinilint` as `noinst_PROGRAMS`; conditionally installs `fedabipkgdiff` and `abidb`; links most tools against `$(abs_top_builddir)/src/libabigail.la`; sets include paths and `-fPIC` in `AM_CXXFLAGS`.
- Dependencies/integration/risks/study notes: this file is the build-time link between the test harnesses and the actual CLI tools under test. It also shows that some tests exercise non-installed developer tools (`abisym`, `abinilint`).

## `sources/libabigail/tools/abicompat.cc`
- Purpose: CLI tool that checks whether an application remains ABI-compatible with a library across versions, or in “weak mode” whether one library’s provided interfaces match what an application expects.
- Important symbols/config: `options` models CLI state including debug-info roots, suppressions, redundancy/location toggles, SONAME handling, weak mode, and optional CTF/BTF reader selection. `create_diff_context()` configures reporting and loads suppressions. `read_corpus()` abstracts ELF/XML corpus loading, using `create_best_elf_based_reader` for ELF and `abixml::create_reader` for XML. `perform_compat_check_in_normal_mode()` filters both library corpora down to symbols undefined by the app before diffing `lib1` vs `lib2`; `perform_compat_check_in_weak_mode()` compares expected undefined functions/variables against provided ones in both directions and reports type diffs via `fn_change` / `var_change`.
- Dependencies/integration/risks/study notes: this is a major integration point between tools-utils, corpus loading, suppression handling, and comparison/reporting APIs. Visible risks: CLI parsing is permissive and precedence-based; `--list-undefined-symbols` only prints undefined function symbols despite its name/help text; `opts.unknow_option` is a cosmetic typo; and `fail_no_debug_info` is enforced asymmetrically for `app`/`lib2` vs `lib1` (for `lib1` it prints an error but does not immediately return).
