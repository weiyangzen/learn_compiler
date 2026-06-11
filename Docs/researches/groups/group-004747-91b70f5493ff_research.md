## `sources/libabigail/tests/mockfedabipkgdiff.in`
- Purpose: offline test wrapper for `fedabipkgdiff`; it monkey-patches Koji access so tests can run without network and read package artifacts from `tests/data/test-fedabipkgdiff`.
- Important symbols/config: `ABIPKGDIFF`, `FEDABIPKGDIFF`, `INPUT_DIR`, `OUTPUT_DIR`, `TEST_TOPDIR`; in-memory fixtures `packages`, `builds`, `rpms`; `DOWNLOAD_CACHE_DIR` created under test output; `run_fedabipkgdiff()` patches `koji.ClientSession`, `fedabipkgdiff.DEFAULT_KOJI_TOPURL`, `DEFAULT_ABIPKGDIFF`, and `get_download_dir`.
- Dependencies: Python stdlib (`os`, `tempfile`, import machinery), `six`, `unittest.mock.patch`; dynamically loads the real `fedabipkgdiff` source file via `load_source`.
- Integration role: provides a local Koji API surface through `MockClientSession` methods `getPackage`, `getBuild`, `listBuilds`, `getRPM`, `listRPMs`, then dispatches to `fedabipkgdiff_mod.main()`.
- Risks: fixture integrity is manual across three globals; lookup helpers use `[0]` and will raise on missing data; broad `except:` in `load_source` hides loader-specific failures; behavior depends on the real module exposing the patched names.
- Study notes: this is effectively a test double for Koji plus a launcher; adding new Fedora build scenarios means updating all three fixture tables consistently.

## `sources/libabigail/tests/print-diff-tree.cc`
- Purpose: small CLI utility to read two ELF files, compute a corpus diff with libabigail, and print the diff tree for inspection/debugging.
- Important symbols/config: `options` struct, `parse_command_line`, flags `--categorize-redundancy` and `--apply-filters`; `main()` calls `dwarf::read_corpus_from_elf`, `compute_diff`, `apply_filters_and_categorize_diff_node_tree`, and `print_diff_tree`.
- Dependencies: `abg-comparison.h`, `abg-dwarf-reader.h`, DWARF frontend status codes, libabigail diff/corpus APIs.
- Integration role: developer-facing test/debug binary for examining diff-tree structure and filter/redundancy behavior outside the higher-level test harnesses.
- Risks: `opts.apply_filters` does not select a different path from `categorize_redundancy`; both trigger the same helper; no quoting/escaping for paths; returns generic `1` on most failures.
- Study notes: the two overloads at file end are convenience wrappers forwarding to `std::cout`; the core logic is the ELF-to-corpus-to-diff pipeline.

## `sources/libabigail/tests/runtestabidb1.sh.in`
- Purpose: smoke test for `abidb` against real local system binaries and libraries, relying on `debuginfod-find` to fetch debug info.
- Important symbols/config: resolves `ABIDW`, `ABIDIFF`, `ABIDB`; creates a temp git repo and runs `abidb --submit` on shared libraries from `ldd`, then `abidb --check` on `/bin/sh`, `/bin/ls`, `/bin/make`.
- Dependencies: shell tools `git`, `ldd`, `eu-readelf`, `debuginfod-find`; built tools in `@abs_top_builddir@/tools`; source `tools/abidb`.
- Integration role: validates `abidb` git-backed database flow on ambient distro binaries rather than bundled fixtures.
- Risks: environment-sensitive and non-hermetic; library enumeration uses backticks plus `ldd|grep|awk`; skipped binaries silently reduce coverage when debuginfo is unavailable.
- Study notes: this is closer to a runtime integration probe than a deterministic unit/regression test.

## `sources/libabigail/tests/runtestabidb2.sh.in`
- Purpose: regression test for `abidb`/`abicompat` using a locally built shared library and client, then intentionally breaking ABI compatibility.
- Important symbols/config: builds `libabidb2.so` from `abidb2so.c`, submits it to `abidb`, links `abidb2client`, checks compatibility, rebuilds the library from `abidb2soBAD.c`, and expects `abicompat --check` failure.
- Dependencies: `gcc`, `git`, `eu-readelf`, `debuginfod-find`, `abidw`, `abidb`, `abicompat`.
- Integration role: exercises submit/check/update workflow plus ABI break detection using a controlled synthetic library.
- Risks: no `set -e`, so correctness relies on manual `RESULT_CODE` handling; cleanup is manual rather than `trap`-based; success path is inverted and easy to misread.
- Study notes: useful as a minimal end-to-end example of `abidb` storing one ABI revision and rejecting a later incompatible one.

## `sources/libabigail/tests/runtestabidb3.sh.in`
- Purpose: negative test ensuring `abidb --submit` fails for a shared library built without debug info.
- Important symbols/config: builds `libtestnodebuginfo.so` from `test-no-debug-info.cc`, runs `abidb --submit`, and treats non-zero exit as expected success.
- Dependencies: `git`, `gcc`/`g++`, `eu-readelf`, `debuginfod-find`, `abidw`, `abidb`, `abicompat`.
- Integration role: covers failure handling when required ABI extraction metadata is missing.
- Risks: `g++` is used but only `gcc` is prereq-checked; cleanup again is not trap-protected; output inspection is via git dump, not structured assertions.
- Study notes: complements `runtestabidb2` by validating the tool’s refusal path instead of compatibility analysis.

## `sources/libabigail/tests/runtestcanonicalizetypes.sh.in`
- Purpose: self-diff sanity test ensuring `abidiff file file` produces no output for selected libabigail object files.
- Important symbols/config: iterates `abg-tools-utils`, `abg-hash`, `abg-ini`, `abg-writer`; uses `abidiff --no-default-suppression`; accumulates failures into `runtestcanonicalizetypes.output.final.txt`.
- Dependencies: built `abidiff`; object files under `@top_builddir@/src/.libs`.
- Integration role: catches non-canonical internal type representations that would cause self-comparison noise.
- Risks: backtick execution plus redirection is unusual shell style; `finaloutputfile` is never cleared before loop; failures are detected only by non-empty stdout.
- Study notes: the underlying invariant is “same binary compared to itself must be ABI-identical and report-empty”.

## `sources/libabigail/tests/runtestdefaultsupprs.py.in`
- Purpose: tests loading of default suppression files for both `abidiff` and `abipkgdiff` through environment variables.
- Important symbols/config: `abidiff_test_specs` and `abipkgdiff_test_specs` 5-tuples; env vars `LIBABIGAIL_DEFAULT_SYSTEM_SUPPRESSION_FILE` and `LIBABIGAIL_DEFAULT_USER_SUPPRESSION_FILE`; creates `default.abignore`.
- Dependencies: Python stdlib, built `abidiff`/`abipkgdiff`, external `diff`.
- Integration role: verifies CLI tools honor suppression sources injected through the “default suppression” environment mechanism rather than explicit `--suppressions`.
- Risks: both runner functions `return` inside the first loop iteration, so only the first spec is exercised; `run_abipkgdiff_tests` writes an error using undefined variable `e`; `ensure_output_dir_created` has awkward indentation and broad `except:`.
- Study notes: most valuable part is the env-var toggling logic around otherwise identical diff commands.

## `sources/libabigail/tests/runtestdefaultsupprspy3.sh.in`
- Purpose: thin shell wrapper to execute `runtestdefaultsupprs.py` with the configured Python 3 interpreter.
- Important symbols/config: `@PYTHON3_INTERPRETER@ "@abs_top_builddir@/tests/runtestdefaultsupprs.py"`.
- Dependencies: shell plus configured Python 3.
- Integration role: ensures the same suppression test suite is exercised under Python 3 explicitly.
- Risks: essentially none in-script; all logic lives in the Python runner.
- Study notes: this exists because the `.py.in` script uses a templated interpreter and may otherwise be run differently by the harness.

## `sources/libabigail/tests/runtestfedabipkgdiff.py.in`
- Purpose: regression runner for `fedabipkgdiff`, executed via the offline `mockfedabipkgdiff` wrapper and checked against golden outputs.
- Important symbols/config: `FEDABIPKGDIFF_TEST_SPECS` list covers repo/tag comparisons, explicit RPM paths, arch-qualified NVRs, and `--self-compare`; command always adds `--no-default-suppression --show-identical-binaries --clean-cache`.
- Dependencies: Python stdlib, `diff`, built `tests/mockfedabipkgdiff`, test data tree with package fixtures and expected reports.
- Integration role: high-level acceptance suite for Fedora-package comparison semantics without external Koji/network dependency.
- Risks: result aggregation uses boolean `&=` but no subprocess exit-code validation before diffing; output path naming contains at least one inconsistent “type-suppr” artifact; broad `except:` in output dir creation.
- Study notes: the spec table documents the expected supported argument shapes for `fedabipkgdiff`.

## `sources/libabigail/tests/runtestfedabipkgdiffpy3.sh.in`
- Purpose: Python 3 wrapper for the Fedora package diff test suite, including PATH manipulation so `/usr/bin/env python` resolves to Python 3.
- Important symbols/config: creates temp dir, symlinks `python` to `@PYTHON3_INTERPRETER@`, prepends to `PATH`, runs `runtestfedabipkgdiff.py`, and cleans up via `trap`.
- Dependencies: shell, `mktemp`, `ln`, configured Python 3.
- Integration role: specifically covers Python-3 execution of scripts/tooling that still use generic `env python` shebangs.
- Risks: assumes `ln -s` and `unlink` semantics; if temp setup fails early the cleanup path may be noisy.
- Study notes: the PATH shim is the main point; it is compensating for shebang behavior, not tool logic.

## `sources/libabigail/tests/runtestslowselfcompare.sh.in`
- Purpose: optional slow self-check that runs `abidw --abidiff` on `libabigail.so` against its own generated ABI XML.
- Important symbols/config: gated by `ENABLE_SLOW_TEST`; target is `@top_builddir@/src/.libs/libabigail.so`.
- Dependencies: built `abidw`.
- Integration role: expensive whole-library consistency check, likely excluded from default fast test passes.
- Risks: no explicit failure message beyond shell `-x`; backtick command substitution is unnecessary and obscures status handling.
- Study notes: this is a broad regression net for serializer/deserializer equivalence on libabigail itself.

## `sources/libabigail/tests/test-abicompat.cc`
- Purpose: C++ harness for `abicompat`, comparing an application or ABI dump against one or two library versions and checking both exit status and emitted report.
- Important symbols/config: `InOutSpec` encodes app/lib paths, optional suppressions, CLI options, expected `abidiff_status`, reference/output reports; large `in_out_specs` table includes weak-mode, BTF, XML/ABI inputs, and suppression scenarios.
- Dependencies: `abg-tools-utils.h`, `test-utils.h`, built `tools/abicompat`, external `diff`, compile-time `WITH_BTF`.
- Integration role: canonical acceptance suite for compatibility analysis across many ABI change shapes and input representations.
- Risks: uses `system()` with shell-assembled command strings; checks `WEXITSTATUS(code)` without `WIFEXITED`; spec data includes at least one path with trailing space (`libtest9-fn-changed-v1.so `), which can be brittle.
- Study notes: the table is the real asset here; it maps feature/bug scenarios directly to expected `abicompat` behavior.

## `sources/libabigail/tests/test-abidiff-exit.cc`
- Purpose: verifies `abidiff` exit codes and textual reports across a very large regression matrix.
- Important symbols/config: `InOutSpec` carries pair paths, optional suppression/header/debug/additional-binary dirs, CLI options, expected `abidiff_status`, and golden outputs; `do_prefix_strings` prefixes source roots; `main()` composes `abidiff` command with `--debug-info-dir*`, `--headers-dir*`, `--added-binaries-dir*`, `--suppressions`.
- Dependencies: `abg-tools-utils.h`, `test-utils.h`, built `tools/abidiff`, external `diff`, compile-time `WITH_BTF`.
- Integration role: central exit-status regression suite for ABI change classification, filtering, suppressions, alternate debug layout, headers-dir support, BTF/ABI/XML inputs, and many historical bug cases.
- Risks: shell command assembly is string-based and unquoted; duplicate entries exist in the table for some region tests; clearing of debug-dir vectors is incomplete before reuse could be worth checking closely when reading the code.
- Study notes: this file is best read as a specification of `abidiff` semantics; the code around the table is mostly command construction and result bookkeeping.

## `sources/libabigail/tests/test-abidiff.cc`
- Purpose: direct library-level diff test for ABIXML/native `.bi` inputs, bypassing the `abidiff` CLI.
- Important symbols/config: `specs[]` lists file pairs and golden reports; uses `guess_file_type` to choose `abixml::read_translation_unit_from_file`, `read_corpus_from_abixml_file`, or `read_corpus_group_from_abixml_file`; computes diff with `show_locs(false)`.
- Dependencies: `abg-tools-utils.h`, `abg-reader.h`, `abg-comparison.h`, `abg-corpus.h`, `test-utils.h`.
- Integration role: validates core reader/diff/report APIs directly, independent of CLI parsing or subprocess behavior.
- Risks: bug visible in second-input corpus-group branch, which reads `first_in_path` instead of `second_in_path`; output dir creation is done once before loop using `specs->out_path`, then again per test.
- Study notes: useful for understanding the three input model layers in libabigail: translation unit, corpus, corpus group.

## `sources/libabigail/tests/test-alt-dwarf-file.cc`
- Purpose: tests `abidw` handling of alternate DWARF debug info files and related validation modes.
- Important symbols/config: each `InOutSpec` provides ELF path, debug info dir, extra `abidw` options, and golden report; options include `--check-alternate-debug-info-base-name`, `--check-alternate-debug-info`, and `--abidiff`.
- Dependencies: built `tools/abidw`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: covers split/alternate debug-info lookup behavior, including real-world regression fixtures like GIMP and libstdc++.
- Risks: pure subprocess/string-shell harness; failures only indicate command or diff mismatch, not which subfeature failed internally.
- Study notes: the key input dimension is `--debug-info-dir`; this is the harness to inspect when studying alt-debug-file support.

## `sources/libabigail/tests/test-annotate.cc`
- Purpose: tests `abidw --annotate` output against expected annotated ABI XML for many binaries/objects.
- Important symbols/config: fixed `abidw` base options `--annotate --no-corpus-path --no-architecture --no-load-undefined-interfaces --no-parameter-names`; `in_out_specs` spans DWARF/common-reader fixtures and historical regressions.
- Dependencies: built `tools/abidw`, `abg-tools-utils.h`, `test-utils.h`, external `diff -w -u`.
- Integration role: regression suite for annotation metadata emitted into ABI XML, with normalization options to keep outputs stable.
- Risks: whitespace-insensitive diff may hide formatting regressions by design; subprocess-only testing gives limited diagnostics beyond diff output.
- Study notes: the disabled fields in the base command show what the project considers nondeterministic or irrelevant for annotation goldens.

## `sources/libabigail/tests/test-core-diff.cc`
- Purpose: unit-style test of the internal shortest-edit-script diff engine on plain strings.
- Important symbols/config: `SESInOutSpec` provides expected report path plus two input strings; uses `compute_ses` and `display_edit_script`.
- Dependencies: `abg-diff-utils.h`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: low-level algorithmic verification beneath ABI diff reporting.
- Risks: returns `problem` as `int`/`bool` with `unsigned result = 1` unused except early return; otherwise straightforward.
- Study notes: this is the most isolated test in the set and good for understanding libabigail’s generic diff utility independent of ABI concepts.

## `sources/libabigail/tests/test-cxx-compat.cc`
- Purpose: Catch2 unit tests for the C++ compatibility wrapper, specifically `abg_compat::optional`.
- Important symbols/config: test cases cover default construction, value presence, throwing on empty `value()`, `value_or`, dereference operators.
- Dependencies: Catch2 via `"lib/catch.hpp"`, `abg-cxx-compat.h`.
- Integration role: validates libabigail’s internal compatibility shim behaves like a minimal `std::optional`.
- Risks: scope is intentionally narrow; it only covers `optional`, not the rest of the compatibility layer.
- Study notes: this is a conventional unit test rather than the subprocess/golden-file pattern used by most of the test suite.

## `sources/libabigail/tests/test-diff-dwarf-abixml.cc`
- Purpose: compares an ELF/DWARF binary directly against an ABIXML file using the `abidiff` CLI.
- Important symbols/config: `InOutSpec` carries ELF path, ABI path, golden report, output path; command adds `--no-default-suppression --no-architecture`.
- Dependencies: built `tools/abidiff`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: validates cross-format comparison consistency between DWARF-derived and XML-derived ABI representations.
- Risks: only rejects statuses flagged as “error”; ABI-change statuses are accepted, so correctness depends entirely on report diffing.
- Study notes: this is the CLI counterpart to the more library-centric diff tests.

## `sources/libabigail/tests/test-diff-dwarf.cc`
- Purpose: direct-library ABI diff regression suite for ELF files with DWARF debug info.
- Important symbols/config: large `in_out_specs` table of ELF pairs and goldens; `dwarf::read_corpus_from_elf` loads corpora, `compute_diff` creates `corpus_diff`, and only `d->has_changes()` emits a report.
- Dependencies: `abg-dwarf-reader.h`, `abg-comparison.h`, `abg-tools-utils.h`, `test-utils.h`; optional Rust case under `HAVE_DW_LANG_Rust_enumerator`.
- Integration role: validates core DWARF reader plus diff engine without going through the CLI.
- Risks: duplicate entry for `test3`; both reads share a single `status` variable and do not inspect it directly; no per-test counter/summary, only aggregate boolean.
- Study notes: setting corpus paths back to relative fixture names affects report stability and is easy to miss.

## `sources/libabigail/tests/test-diff-filter.cc`
- Purpose: large concurrent regression harness for `abidiff` report filtering, redundancy handling, harmless/leaf modes, and many bug-specific cases.
- Important symbols/config: `InOutSpec` includes ELF pair, raw `abidiff` options, golden/output paths; `test_task` executes each case in a worker queue sized by `get_number_of_threads()`.
- Dependencies: `abg-workers.h`, `abg-tools-utils.h`, `test-utils.h`, built `tools/abidiff`, external `diff`; optional `WITH_CTF`.
- Integration role: stress-tests CLI filtering/reporting behavior at scale while parallelizing expensive subprocess work.
- Risks: many spec strings have trailing spaces in paths/report names; `diff_cmd` is only populated on mismatch, not on command failure; shell command strings are unquoted.
- Study notes: the spec table effectively documents the filter option matrix: `--harmless`, `--leaf-changes-only`, `--redundant`, `--no-added-syms`, `--impacted-interfaces`, `--ctf`, etc.

## `sources/libabigail/tests/test-diff-pkg.cc`
- Purpose: comprehensive package-level regression harness for `abipkgdiff` across directory packages, tarballs, RPM/DEB inputs, optional debuginfo/devel packages, suppressions, self-checks, and CTF variants.
- Important symbols/config: `InOutSpec` holds main package paths, CLI options, suppression path, optional debug/devel package paths for both sides, and golden/output reports; `test_task` expands comma-separated debug package lists into repeated `--d1/--d2` args and adds `--devel1/--devel2`.
- Dependencies: `config.h` feature macros (`WITH_TAR`, `WITH_RPM`, `WITH_RPM_ZSTD`, `WITH_DEB`, `WITH_CTF`, `WITH_SYMLINKS_KEPT_IN_DIST`), `abg-workers.h`, `abg-tools-utils.h`, `test-utils.h`, built `tools/abipkgdiff`, external `diff`.
- Integration role: this is the package-comparison acceptance suite and one of the main end-to-end specs for `abipkgdiff` behavior under real packaging ecosystems.
- Risks: shell command strings are large and unquoted; `split_string(..., ", ", ...)` assumes a specific separator format in debug package lists; unlike `test-diff-filter`, command-failure diagnostics are sparse and `diff_cmd` is never set.
- Study notes: the table is the important artifact here; it encodes supported packaging modes, expected suppression-merging rules, and distro-specific regression fixtures across RPM/DEB/CTF.
