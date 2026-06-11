## `sources/llvm-project/llvm/utils/lit/tests/verbosity.py`
- Purpose: exhaustive lit regression test for stdout/stderr verbosity controls, alias flags, and precedence between `--quiet`, `--verbose`, `--show-all`, `--test-output`, `--print-result-after`, `--progress-bar`, `--terse-summary`, and diagnostic filtering.
- Important symbols/config: the file is entirely `RUN:` and `FileCheck` directives; named check prefixes like `NO-ARGS`, `VERBOSE`, `QUIET`, `DEBUG`, `SHOW-ALL`, `RESULT-OFF`, and combination cases encode the expected UI contract.
- Dependencies: lit substitutions such as `%{lit}`, `%{inputs}`, `%t`; `FileCheck`; shell redirection; the `verbosity` input suite with five known-result tests and config diagnostics.
- Integration role: locks down user-visible reporting behavior for lit’s CLI and diagnostics pipeline, including stderr log filtering and summary shaping.
- Risks: high brittleness to formatting changes, wording tweaks, line ordering, and progress/summary interactions; many cases duplicate expected output, so behavior edits require broad synchronized updates.
- Study notes: precedence is tested both semantically and by option order; `--diagnostic-level` affects stderr only, while `--test-output` and `--print-result-after` independently control inline output vs result printing.

## `sources/llvm-project/llvm/utils/lit/tests/windows-pools.py`
- Purpose: regression test for lit’s Windows worker-pool sharding logic.
- Important symbols/config: synthesizes 20 `.txt` tests plus a minimal `lit.cfg`; environment variable `LIT_WINDOWS_MAX_WORKERS_PER_POOL` and `-j` drive expected pool counts and worker distributions.
- Dependencies: `%{python}` to generate files, `%{lit}`, `FileCheck`, environment injection via `env`.
- Integration role: validates scheduler output such as `Using 2 pools balancing 20 workers total distributed as [10, 10]`, which documents Windows-specific process scaling.
- Risks: output-string coupling; assumes lit reports pool distribution text only when multiple pools are used.
- Study notes: covers capped-by-test-count, uneven balancing, and single-pool/no-distribution-report cases.

## `sources/llvm-project/llvm/utils/lit/tests/xfail-cl.py`
- Purpose: verifies CLI and environment-based XFAIL overrides, exclusions, and precedence.
- Important symbols/config: `--xfail`, `--xfail-not`, `--exclude-xfail`, `LIT_XFAIL`, `LIT_XFAIL_NOT`; `CHECK-FILTER`, `CHECK-EXCLUDED`, and `CHECK-OVERRIDE` encode expected status transitions.
- Dependencies: `%{lit}`, `%{inputs}/xfail-cl`, environment variables, `FileCheck`.
- Integration role: protects lit’s external XFAIL selection/filtering path without requiring source test edits.
- Risks: matching uses explicit suite/test names, so renames in test data break expectations; DAG checks tolerate order but still lock exact status classes.
- Study notes: the key invariant is that `xfail-not` always wins over any positive XFAIL source, including mixed env and CLI input.

## `sources/llvm-project/llvm/utils/lit/tests/xunit-output-report-failures-only.py`
- Purpose: validates XUnit XML generation when lit is asked to report failures only.
- Important symbols/config: `--report-failures-only --xunit-xml-output %t.xunit.xml`; checks only one failing testcase is serialized and failure text is XML-safe via CDATA splitting.
- Dependencies: `%{lit}`, `%{inputs}/xunit-output`, `FileCheck`.
- Integration role: regression coverage for CI/reporting consumers that expect reduced XML output.
- Risks: tightly coupled to XML formatting and escaping strategy for `]]>` inside failure text.
- Study notes: confirms suite/test counts shrink to only included failures, not all discovered tests.

## `sources/llvm-project/llvm/utils/lit/tests/xunit-output.py`
- Purpose: broader XUnit XML regression test covering pass, fail, skipped/excluded, missing-feature, and unsupported cases.
- Important symbols/config: `UNSUPPORTED: system-windows`; optional `xmllint` well-formedness check; expected attributes for `tests`, `failures`, `skipped`, `time`, and per-test skip messages.
- Dependencies: `%{lit}`, shell `sh`, optional `xmllint`, `FileCheck`, xunit input suite.
- Integration role: stabilizes lit’s XML schema/output contract for test infrastructure.
- Risks: platform exclusion indicates Windows-specific output differences; XML text and time formatting are brittle surfaces.
- Study notes: distinguishes three skip reasons in XML: not selected, missing feature, unsupported configuration.

## `sources/llvm-project/llvm/utils/lldbDataFormatters.py`
- Purpose: LLDB Python formatters/synthetic children providers for common LLVM types.
- Important symbols/config: `__lldb_init_module` registers summaries/providers for `SmallVector`, `ArrayRef`, `SmallString`, `StringRef`, `ConstString`, `PointerIntPair`, `PointerUnion`, `DenseMap`, `DenseSet`, `Expected`, and `SmallBitVector`.
- Dependencies: `lldb` Python API, `collections`, `typing`; deep reliance on LLVM C++ layout details and template argument ordering.
- Integration role: improves debugger inspection of LLVM data structures without recompilation or custom C++ plugins.
- Risks: layout-coupled code can silently rot as LLVM internals change; several heuristics are explicitly imperfect, notably `DenseMapSynthetic` with tombstones and `PointerUnion` tag recovery; weak error handling often returns partial/empty synthetic state.
- Study notes: `StringRefSummaryProvider` caps reads using LLDB’s `target.max-string-summary-length`; `ExpectedSynthetic` handles `reference_wrapper` specially; `DenseMapSummary` warns on a single tombstone because the uniqueness heuristic cannot disambiguate it.

## `sources/llvm-project/llvm/utils/llvm-gisel-cov.py`
- Purpose: summarizes GlobalISel coverage binary data files by backend and optionally percentage of total rules.
- Important symbols/config: `backend_int_pair`, `FileFormatError`, `--num-rules BACKEND=NUM`; parser expects NUL-terminated backend names followed by 64-bit rule IDs ending with sentinel `2**64 - 1`.
- Dependencies: `argparse`, `struct`, binary coverage file format.
- Integration role: lightweight reporting tool for offline GlobalISel rule coverage artifacts.
- Risks: `backend_int_pair` checks `sep is None`, but `str.partition` never returns `None`; malformed `--num-rules` without `=` will fall through to later validation oddly. The percentage print expression is also wrong: string formatting happens before `* 100`, so it repeats the formatted string instead of multiplying the numeric ratio.
- Study notes: `covered_rules` keys are backend byte strings, not decoded text; this matters when matching `--num-rules` keys.

## `sources/llvm-project/llvm/utils/llvm-lit/CMakeLists.txt`
- Purpose: generates the `llvm-lit` launcher script and Windows wrapper from configured source/build-tree config mappings.
- Important symbols/config: global property `LLVM_LIT_CONFIG_FILES`, helper `get_llvm_lit_path`, `LLVM_LIT_CONFIG_MAP`, `configure_file`, and `CMAKE_CFG_INTDIR` handling for single- vs multi-config generators.
- Dependencies: LLVM CMake helper macros/functions like `make_paths_relative`; template files `llvm-lit.in` and `llvm-lit.cmd.in`.
- Integration role: bridges CMake build metadata into the Python launcher so lit can remap source configs to generated site configs.
- Risks: interleaved main/site config pair assumption is implicit; malformed global property length or odd pairing would misgenerate `map_config` calls.
- Study notes: multi-config builds emit one launcher per build mode by substituting `CMAKE_CFG_INTDIR` occurrences in output paths.

## `sources/llvm-project/llvm/utils/llvm-lit/llvm-lit.cmd.in`
- Purpose: Windows batch shim for launching the generated `llvm-lit` Python script.
- Important symbols/config: expands `@Python3_EXECUTABLE@` and `@LIT_FILE_NAME@`, forwards `%*`, exits with `%errorlevel%`.
- Dependencies: generated by CMake from `llvm-lit.cmd.in`.
- Integration role: standard Windows entrypoint alongside the Python script.
- Risks: depends on correct quoting and on `%~dp0` location semantics; minimal wrapper means no extra environment normalization.
- Study notes: script is intentionally tiny because most logic lives in `llvm-lit.in`.

## `sources/llvm-project/llvm/utils/llvm-lit/llvm-lit.in`
- Purpose: configured Python launcher for lit with built-in config remapping and parameters.
- Important symbols/config: `config_map`, `map_config`, `builtin_parameters`, injected `@LLVM_LIT_CONFIG_MAP@`, `llvm_source_root`, optional `use_normalized_slashes`, and `lit.main.main`.
- Dependencies: `os`, `sys`, `lit.util`; relies on a configured `path(...)` helper inserted via `LLVM_LIT_PATH_FUNCTION`.
- Integration role: runtime adapter between build-tree layout and the `lit` package, ensuring tests discover site configs and default parameters like `build_mode`.
- Risks: `path` is not defined in this template itself, only through injected config text; breakage in template expansion would make the launcher invalid.
- Study notes: launcher prepends `llvm/utils/lit` to `sys.path` instead of requiring an installed `lit` package.

## `sources/llvm-project/llvm/utils/llvm-locstats/CMakeLists.txt`
- Purpose: builds the `llvm-locstats` utility as a copied Python script target when utils/tools are enabled.
- Important symbols/config: custom command copying `llvm-locstats.py` to `${LLVM_TOOLS_BINARY_DIR}/llvm-locstats`, target dependency on `llvm-dwarfdump`, conditional `EXCLUDE_FROM_ALL`.
- Dependencies: LLVM CMake vars `LLVM_INCLUDE_UTILS`, `LLVM_INCLUDE_TOOLS`, `LLVM_BUILD_TOOLS`.
- Integration role: installs a runnable script into the tools binary dir adjacent to `llvm-dwarfdump`.
- Risks: copy-only packaging means no shebang rewriting or dependency vendoring; tool assumes runtime Python availability.
- Study notes: target exists mostly as deployment glue, not compilation.

## `sources/llvm-project/llvm/utils/llvm-locstats/llvm-locstats.py`
- Purpose: post-processes `llvm-dwarfdump --statistics` JSON into console summaries or matplotlib plots for debug-location coverage.
- Important symbols/config: `TAINT_VALUE`, `LocationStats`, `coverage_buckets`, `parse_locstats`, `verify_program_inputs`; flags select locals vs params, ignore entry values, plotting, and comparison mode.
- Dependencies: `llvm-dwarfdump` executable located beside the script, `json.loads`, `subprocess.Popen`, optional `matplotlib`.
- Integration role: analysis/reporting frontend over DWARF statistics produced by LLVM tooling.
- Risks: percentage calculations use `ceil(self.scope_bytes_covered * 100.0) / self.scope_bytes`, which rounds before division rather than after final percentage computation. Error handling around subprocess failures is mostly TODOs. The tool assumes exact JSON key strings from `llvm-dwarfdump`, so schema drift will break it.
- Study notes: `ignore_debug_entry_values` changes both the numerator bytes and the bucket key names it reads from JSON; comparison mode only plots and does not print tabular diffs.

## `sources/llvm-project/llvm/utils/llvm-mca-compare.py`
- Purpose: compares JSON output from `llvm-mca` across one or more input files, printing tables or generating plots.
- Important symbols/config: `Summary`, `run_llvm_mca_tool`, `console_print_results`, `draw_plot_files_summary`, `draw_plot_resource_pressure`; required `--llvm-mca-binary`, optional forwarded `--args`, `-plot`, and `-plot-resource-pressure`.
- Dependencies: `llvm-mca -json`, `json.loads`, `subprocess.Popen`, optional `termtables`, optional `matplotlib`.
- Integration role: convenience analysis script for microarchitecture simulation comparisons.
- Risks: command construction uses `split(" ")`, so quoted forwarded args/path components with spaces will break. It assumes uniform iteration counts/resources across files. Error handling is broad and exits on malformed JSON.
- Study notes: resource pressure is extracted only from `InstructionIndex == code_region_instructions_len`, meaning per-iteration totals, not per-instruction rows.

## `sources/llvm-project/llvm/utils/llvm-original-di-preservation.py`
- Purpose: consumes debugify/original-DI JSONL bug reports and emits HTML or terminal-friendly summaries, with optional deduplication.
- Important symbols/config: bug classes `DILocBug`, `DISPBug`, `DIVarBug`; `print_bugs_yaml`; `generate_html_report`; `get_json_chunk`; `--reduce`, `--report-html-file`, `--acceptance-test`.
- Dependencies: `json.loads`, `re`, `defaultdict`, `OrderedDict`, filesystem access.
- Integration role: reporting layer for debug info preservation validation pipelines and acceptance tests.
- Risks: lookup defaults mistakenly use literal keys `"bugs_file"`/`"bugs_pass"` instead of variables when retrieving existing per-file/pass lists, so previously accumulated bugs are not read back through `.get(...)`; practical persistence still works when assigned later, but the retrieval is clearly wrong. HTML generation does no escaping of cell contents. Chunking starts at line `0`, while reader counts from `1`, so the first pass still works but indexing is nonintuitive.
- Study notes: `--acceptance-test` treats missing input files as success, matching “no errors emitted means no report file produced”; `reduced_key` strips hex addresses from origin stack traces for cross-file deduplication.

## `sources/llvm-project/llvm/utils/llvm-test-mustache-spec/CMakeLists.txt`
- Purpose: builds the `llvm-test-mustache-spec` utility.
- Important symbols/config: `add_llvm_utility(llvm-test-mustache-spec llvm-test-mustache-spec.cpp)` and link against `LLVMSupport`.
- Dependencies: standard LLVM utility build macros.
- Integration role: adds a conformance-test executable for LLVM’s Mustache implementation.
- Risks: no test target here; build-only glue.
- Study notes: minimal CMake because all logic is in the C++ driver.

## `sources/llvm-project/llvm/utils/llvm-test-mustache-spec/llvm-test-mustache-spec.cpp`
- Purpose: driver that runs mustache-spec JSON cases against LLVM’s `Mustache` renderer and reports successes, expected failures, and real failures.
- Important symbols/config: `XFailTestNames` maps spec filenames to known unsupported test names; `TestData`, `registerPartials`, `evaluateTest`, `runTest`, `ReportErrors`.
- Dependencies: LLVM `json`, `Mustache`, `CommandLine`, `MemoryBuffer`, `Error`, `Path`; spec JSON schema with `tests`, `template`, `expected`, `name`, `data`, optional `partials`.
- Integration role: conformance harness for Mustache support status inside LLVMSupport.
- Risks: `TestData` stores `StringRef` and `Value*` into the parsed JSON object; safe within `runTest`, but lifetime-bound to the owning `json::Value`. XFAIL list is static and filename-based, so spec updates require manual maintenance.
- Study notes: current expectations explicitly exclude dynamic names, inheritance, lambdas, and triple mustache support; an XFAIL that starts passing is reported as failure to force cleanup of the list.

## `sources/llvm-project/llvm/utils/llvm-testing-tools/pyproject.toml`
- Purpose: packaging metadata for Python-distributed LLVM testing tool wrappers.
- Important symbols/config: project name `llvm_testing_tools`, version `23.0.0`, package discovery under `src`, packaged data `binaries/*`, console scripts `split-file` and `FileCheck`.
- Dependencies: `setuptools`, `wheel`.
- Integration role: makes selected LLVM test binaries installable/invokable via Python package entry points.
- Risks: package assumes matching binaries exist in package data; script names shadow common system tools intentionally.
- Study notes: no dynamic versioning here; version is fixed in metadata.

## `sources/llvm-project/llvm/utils/llvm-testing-tools/src/llvm_testing_tools/__init__.py`
- Purpose: empty package marker.
- Important symbols/config: none.
- Dependencies: package import machinery only.
- Integration role: allows `llvm_testing_tools` package discovery.
- Risks: none visible.
- Study notes: behavior lives entirely in `wrapper.py`.

## `sources/llvm-project/llvm/utils/llvm-testing-tools/src/llvm_testing_tools/wrapper.py`
- Purpose: generic console-script wrapper that dispatches to packaged test binaries by executable basename.
- Important symbols/config: `run_test_tool`, `importlib.resources.files("llvm_testing_tools").joinpath("binaries")`, `subprocess.run`.
- Dependencies: packaged binary payloads, `sys.argv[0]` naming, Python stdlib.
- Integration role: one wrapper implementation serves multiple console scripts declared in `pyproject.toml`.
- Risks: does not set `check=True`; errors propagate only through returned exit code. Assumes the entry-point name exactly matches a packaged binary filename.
- Study notes: stdin is forwarded, but stdout/stderr are inherited implicitly from the parent process.

## `sources/llvm-project/llvm/utils/merge-json.py`
- Purpose: merges multiple JSON files, intended for `compile_commands.json` style arrays.
- Important symbols/config: optional `-o`, positional `json_files`, dedup via `json.dumps(entry, sort_keys=True)`.
- Dependencies: `argparse`, `json`.
- Integration role: build-helper script for combining compilation databases.
- Risks: silently ignores unreadable or malformed files. `args.o` defaults to `None`, but the script always does `open(args.o, "w")`, so omitting `-o` will fail late. Dedup loses original ordering.
- Study notes: dedup is entry-wise structural, not keyed by file path or command.

## `sources/llvm-project/llvm/utils/merge-stats.py`
- Purpose: merges JSON `.stats` files by summing values per key.
- Important symbols/config: top-level script, global `result` dict, stderr warning on parse failure.
- Dependencies: `json`, `sys`.
- Integration role: lightweight reducer for LLVM-generated stats artifacts.
- Risks: broad `except` hides all parse/load errors; assumes every JSON value is addable with `+`.
- Study notes: script executes on import because logic is at top level, so it is meant only as a standalone program.

## `sources/llvm-project/llvm/utils/mlgo-utils/CMakeLists.txt`
- Purpose: defines lit-based tests for `mlgo-utils`.
- Important symbols/config: `configure_lit_site_cfg`, `add_lit_testsuite(check-mlgo-utils ...)`, dependencies on `FileCheck`, `not`, `count`, `split-file`, `yaml2obj`, `llvm-objcopy`.
- Dependencies: lit infrastructure and listed LLVM tools.
- Integration role: wires the Python package/tests into the LLVM test suite.
- Risks: test suite only exists when `LLVM_INCLUDE_TESTS` is enabled.
- Study notes: tests execute from the binary dir but source from the configured current binary tree.

## `sources/llvm-project/llvm/utils/mlgo-utils/IR2Vec/generateTriplets.py`
- Purpose: generates IR2Vec/MIR2Vec triplet corpora plus `entity2id.txt`, `relation2id.txt`, and `train2id.txt`.
- Important symbols/config: `OPT_LEVELS`, `DEFAULT_MAX_WORKERS`, `TripletResult`, `IR2VecTripletGenerator`, modes `llvm`/`mir`, parallel file processing via `ThreadPoolExecutor`.
- Dependencies: `opt`, `llvm-ir2vec`, filesystem, `subprocess`, `pathlib`, logging.
- Integration role: data-preparation utility for MLGO/IR2Vec workflows using LLVM artifacts.
- Risks: `_parse_triplet_output` trusts `MAX_RELATION=` format and uses `int(...)` without validation. In MIR mode, `_generate_entity2id` rereads the file list and uses the first file as target proxy. Failed subprocesses are largely squashed into empty outputs, which can hide systemic issues.
- Study notes: deduplication is set-based at the triplet-string level; relation IDs differ by mode, with LLVM reserving `Type=0` and MIR starting `Next=0`.

## `sources/llvm-project/llvm/utils/mlgo-utils/combine_training_corpus.py`
- Purpose: CLI entrypoint for combining multiple training corpora.
- Important symbols/config: `parse_args_and_run`, `--root_dir`, shared verbosity flags, delegates to `combine_training_corpus_lib.combine_corpus`.
- Dependencies: `mlgo.corpus.combine_training_corpus_lib`, `mlgo.corpus.flags`.
- Integration role: top-level script wrapper, duplicated in packaged module path.
- Risks: thin wrapper only; behavior depends entirely on library.
- Study notes: this file and `mlgo/corpus/combine_training_corpus.py` are functionally mirrored.

## `sources/llvm-project/llvm/utils/mlgo-utils/extract_ir.py`
- Purpose: CLI entrypoint for extracting embedded bitcode/command lines into an MLGO corpus.
- Important symbols/config: accepts `--input`, `--input_type`, `--output_dir`, `--thinlto_build`, section-name overrides, and delegates to `extract_ir_lib`.
- Dependencies: `mlgo.corpus.extract_ir_lib`, shared flags.
- Integration role: repository-level wrapper for the packaged module implementation.
- Risks: duplicates library-fronting logic, so keeping this and the module version in sync matters.
- Study notes: local ThinLTO is special-cased to allow `--input` omission.

## `sources/llvm-project/llvm/utils/mlgo-utils/make_corpus.py`
- Purpose: CLI entrypoint for creating a corpus from arbitrary `.bc` files.
- Important symbols/config: `--input_dir`, `--output_dir`, `--default_args`; delegates to `make_corpus_lib`.
- Dependencies: `mlgo.corpus.make_corpus_lib`.
- Integration role: wrapper for standalone/script-tree usage.
- Risks: warns that resulting corpus may not represent the right training stage; no validation beyond library behavior.
- Study notes: mirrored by `mlgo/corpus/make_corpus.py`.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/__init__.py`
- Purpose: package version definition for `mlgo-utils`.
- Important symbols/config: `__versioninfo__ = (23, 0, 0)` and dynamic `__version__` with UTC timestamp suffix `devYYYYMMDDHHMM`.
- Dependencies: `datetime`, `timezone`.
- Integration role: supports dynamic version extraction from `pyproject.toml`.
- Risks: builds at different times get different version strings from identical sources.
- Study notes: versioning is intentionally dev-suffixed, not a stable release tag.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/__init__.py`
- Purpose: empty subpackage marker for corpus utilities.
- Important symbols/config: none.
- Dependencies: package import machinery only.
- Integration role: namespace container for corpus modules.
- Risks: none visible.
- Study notes: all behavior is in sibling modules.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus.py`
- Purpose: packaged CLI entrypoint for combining training corpora.
- Important symbols/config: same as the repository-level wrapper: `--root_dir`, verbosity flags, `combine_training_corpus_lib.combine_corpus`.
- Dependencies: package-local library modules.
- Integration role: target of the `combine_training_corpus` console script in `pyproject.toml`.
- Risks: duplicated wrapper code must stay aligned with the top-level script copy.
- Study notes: functionality is library-driven; this file mostly exists for packaging.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus_lib.py`
- Purpose: merges multiple corpus manifests into a single `corpus_description.json`.
- Important symbols/config: `_FILE_NAME = "corpus_description.json"`, `combine_corpus`, glob pattern `root_dir/*/corpus_description.json`.
- Dependencies: `glob`, `json`, `os`, `logging`.
- Integration role: shared implementation behind corpus-combination scripts and tests.
- Risks: assumes only `modules` may differ; any other mismatch raises `ValueError`. If no matching subcorpus manifests exist, it still writes an output with only `"modules": []`.
- Study notes: output module paths are namespaced by each subdirectory name, preserving origin.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir.py`
- Purpose: packaged CLI entrypoint for IR extraction, mirroring the top-level wrapper.
- Important symbols/config: same option surface as `utils/mlgo-utils/extract_ir.py`.
- Dependencies: `extract_ir_lib`, shared verbosity flags.
- Integration role: console-script target `extract_ir`.
- Risks: duplicated entrypoint logic.
- Study notes: most substantive behavior is in `extract_ir_lib.py`.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir_lib.py`
- Purpose: library for discovering object files and extracting embedded command-line and bitcode artifacts into an MLGO corpus.
- Important symbols/config: `TrainingIRExtractor`, `should_include_module`, `get_thinlto_index`, loaders for compile commands, lld params, directories, local ThinLTO, Bazel aquery, `run_extraction`, `write_corpus_manifest`.
- Dependencies: `llvm-objcopy`, filesystem, `multiprocessing`, `subprocess`, `json`, regex, `pathlib`, `shutil`.
- Integration role: core implementation behind `extract_ir` tooling and tests.
- Risks: compile-command parsing uses naive `split()` on `"command"` strings, so shell quoting is not preserved. `_extract_clang_artifacts` asserts single-line `.cmd` content. `write_corpus_manifest` uses `"<UNSPECIFIED>"` override for local ThinLTO, which callers must understand semantically.
- Study notes: extraction path differs sharply by ThinLTO mode: distributed copies object-embedded sections plus an index referenced from the command line, local copies `*.3.import.bc` and `*.thinlto.bc` files directly.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/flags.py`
- Purpose: shared argparse helper for verbosity flags.
- Important symbols/config: `add_verbosity_arguments`, `--verbosity` with choices `DEBUG|INFO|WARNING|ERROR`.
- Dependencies: `argparse.ArgumentParser`.
- Integration role: keeps CLI wrappers consistent.
- Risks: returns strings, leaving consumers to pass them to `logging.basicConfig(level=...)`; that works, but callers assume Python logging accepts the raw string.
- Study notes: default is `INFO`.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus.py`
- Purpose: packaged CLI entrypoint for making a corpus from arbitrary bitcode.
- Important symbols/config: same `--input_dir`, `--output_dir`, `--default_args` surface as the top-level wrapper.
- Dependencies: `make_corpus_lib`.
- Integration role: console-script target `make_corpus`.
- Risks: duplicated wrapper code.
- Study notes: warning about provenance of training bitcode is emitted from `main`.

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus_lib.py`
- Purpose: library for discovering `.bc` files, copying them into a corpus tree, and writing a manifest.
- Important symbols/config: `BITCODE_EXTENSION = ".bc"`, `load_bitcode_from_directory`, `copy_bitcode`, `write_corpus_manifest`.
- Dependencies: `pathlib`, `os`, `shutil`, `json`.
- Integration role: implementation behind `make_corpus` tooling and tests.
- Risks: no deduplication or validation of duplicate relative paths; blindly copies and overwrites. Directory traversal is glob-based and recursive.
- Study notes: manifest always sets `"has_thinlto": False` and includes `global_command_override` from `default_args`.

## `sources/llvm-project/llvm/utils/mlgo-utils/pyproject.toml`
- Purpose: packaging metadata for `mlgo-utils`.
- Important symbols/config: dynamic version from `mlgo.__version__`, console scripts `combine_training_corpus`, `extract_ir`, `make_corpus`, Python `>=3.8`.
- Dependencies: `setuptools`.
- Integration role: turns MLGO corpus utilities into installable Python command-line tools.
- Risks: dynamic timestamped version means wheel/version reproducibility depends on build time.
- Study notes: no package-data section here; package appears pure Python.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/combine_training_corpus_test.py`
- Purpose: lit-executed Python tests for corpus combination behavior.
- Important symbols/config: inline test functions dispatched from `__main__`, `RUN:` setup blocks, `FileCheck` prefixes covering normal combine, empty-folder tolerance, extra-file ignore, and mismatched-corpus error.
- Dependencies: `mlgo.corpus.combine_training_corpus_lib`, lit `%python`, `FileCheck`, Linux requirement.
- Integration role: regression coverage for manifest merge semantics.
- Risks: not a conventional unittest/pytest module; behavior relies on manual function dispatch and lit harness.
- Study notes: tests verify only `modules` and `has_thinlto` behavior; they do not inspect logging output.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/extract_ir_test.py`
- Purpose: lit-executed Python tests for `extract_ir_lib`.
- Important symbols/config: covers compile-command parsing, command generation, lld params, directory scanning, local ThinLTO discovery/extraction, Bazel aquery loading, filter regexes, and ThinLTO index extraction.
- Dependencies: `mlgo.corpus.extract_ir_lib`, lit setup, temporary directories/files.
- Integration role: primary regression net for path construction and input-discovery logic in the extraction library.
- Risks: several comments contain typos (`CHECK-LLD-PARMAS`, `FileChceck` in a comment), though only actual `RUN:` lines affect execution. Tests do not exercise `run_extraction` multiprocessing or real `llvm-objcopy`.
- Study notes: the local ThinLTO tests model the suffix conventions `.3.import.bc` and `.thinlto.bc` explicitly.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/make_corpus_test.py`
- Purpose: lit-executed Python tests for `make_corpus_lib`.
- Important symbols/config: checks recursive `.bc` discovery, copy behavior, and manifest content including `global_command_override`.
- Dependencies: `mlgo.corpus.make_corpus_lib`, lit `%python`, shell `ls`, `FileCheck`.
- Integration role: regression coverage for basic corpus creation helpers.
- Risks: tests are filesystem-structural only; no negative/error-path coverage.
- Study notes: discovered module paths are expected without the `.bc` suffix.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.cfg`
- Purpose: lit configuration for `mlgo-utils` tests.
- Important symbols/config: suite name `mlgo-utils`, `ShTest(execute_external=False)`, suffixes `.py` and `.test`, `PYTHONPATH` injection pointing at `utils/mlgo-utils`, tool substitutions for `split-file`, `yaml2obj`, `llvm-objcopy`, and `%scripts_dir`.
- Dependencies: `lit.formats`, `lit.llvm.llvm_config`, source/object roots from site config.
- Integration role: makes the Python package importable from the source tree and exposes required LLVM tools to tests.
- Risks: depends on source-tree layout and `llvm_config.use_llvm_tool` success.
- Study notes: `config.test_exec_root = config.obj_root`, so tests execute relative to the build tree.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.local.cfg`
- Purpose: local lit feature toggle for optional `pytype` availability.
- Important symbols/config: attempts `import pytype`; on success adds feature `has-pytype`.
- Dependencies: Python import environment.
- Integration role: enables conditional tests/behavior based on local type-checker presence.
- Risks: broad `except` suppresses all import/setup issues.
- Study notes: comment says this is temporary until type checking is enabled in precommit CI.

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.site.cfg.in`
- Purpose: site-config template for `mlgo-utils` lit tests.
- Important symbols/config: sets `config.src_root`, `config.obj_root`, `config.llvm_tools_dir`, initializes `lit.llvm`, then loads `tests/lit.cfg`.
- Dependencies: lit site-config header injection, configured LLVM source/binary/tool paths.
- Integration role: generated build-tree entrypoint that ties generic suite config to a specific build.
- Risks: template correctness is essential for tool/path substitutions.
- Study notes: this is standard two-layer lit config structure: site config sets paths, local config sets suite behavior.

## `sources/llvm-project/llvm/utils/not/CMakeLists.txt`
- Purpose: builds the `not` testing utility.
- Important symbols/config: `add_llvm_utility(not not.cpp)` and link against `LLVMSupport`.
- Dependencies: LLVM build macros.
- Integration role: provides the `not` helper widely used in lit `RUN:` lines.
- Risks: none visible in this build glue.
- Study notes: companion logic is entirely in `not.cpp`.

## `sources/llvm-project/llvm/utils/not/not.cpp`
- Purpose: small test helper that inverts success/failure, optionally expecting a crash.
- Important symbols/config: `--crash`, `ExpectCrash`, crash-report disabling env vars, `sys::findProgramByName`, `sys::ExecuteAndWait`, Windows abort special-case `Result == 3`.
- Dependencies: LLVM Support library facilities plus `windows.h` on Windows.
- Integration role: fundamental lit/testing primitive for asserting failure or crash behavior.
- Risks: success criterion is intentionally nonstandard: without `--crash`, it returns true only when the child exits nonzero but does not crash. Crash detection relies on negative return codes and a Windows-specific abort remap.
- Study notes: it suppresses crash report generation and core files for expected crashes to reduce noise and runtime cost.

## `sources/llvm-project/llvm/utils/pipeline.py`
- Purpose: parses, serializes, counts, splits, removes, copies, and prunes LLVM new-pass-manager pipeline strings represented as nested list objects.
- Important symbols/config: `fromStr`, `toStr`, `count`, `split`, `remove`, `copy`, `prune`; pipeline nodes are `[manager_kind_or_None, payload]`.
- Dependencies: pure Python only; self-tests via `unittest` in `__main__`.
- Integration role: utility library used by `reduce_pipeline.py`.
- Risks: parser is minimal and assumes simple comma/parenthesis grammar with no escaping or whitespace handling. Internal representation is ad hoc and not type-safe.
- Study notes: `prune` removes empty pass-manager nodes after structural edits; the embedded tests document intended semantics well.

## `sources/llvm-project/llvm/utils/prepare-code-coverage-artifact.py`
- Purpose: merges raw profiling data and generates HTML/text coverage reports with `llvm-profdata` and `llvm-cov`.
- Important symbols/config: `merge_raw_profiles`, `prepare_html_report`, `prepare_html_reports`; options `--only-merge`, `--preserve-profiles`, `--use-existing-profdata`, `--unified-report`, `--restrict`, `--compilation-dir`.
- Dependencies: `glob`, filesystem, `subprocess`, LLVM host tools `llvm-profdata` and `llvm-cov`.
- Integration role: CI/build artifact preparation helper for source coverage.
- Risks: positional-argument ordering around `--restrict` is documented as fragile. Script aborts if no binaries are supplied even when only merging profiles might otherwise be useful.
- Study notes: when generating multi-binary unified reports, the first binary is passed positionally and the rest via repeated `-object`.

## `sources/llvm-project/llvm/utils/reduce_pipeline.py`
- Purpose: automated reducer for crashing `opt` new-pass-manager pipelines.
- Important symbols/config: CLI options `--opt-binary`, `--passes`, `--input`, `--output`, `--dont-expand-passes`, `--dont-remove-empty-pm`; multi-step reduction algorithm using `pipeline.py`.
- Dependencies: local `pipeline` module, `subprocess`, `tempfile`, `shutil`.
- Integration role: debugging/minimization tool for pass pipeline crash reproducers.
- Risks: crash reproduction is detected by exact negative return code from the original failing run; non-crash failures are rejected in step 0. The script is top-level procedural code, not a reusable module.
- Study notes: reduction phases are: optional expansion via `-print-pipeline-passes`, confirm failure, split front/back with intermediate IR, trim suffix, then exhaustive single-pass removal sweeps.

## `sources/llvm-project/llvm/utils/reduce_pipeline_test/fake_opt.py`
- Purpose: fake `opt` used to test `reduce_pipeline.py` deterministically.
- Important symbols/config: supports `-passes`, `-print-pipeline-passes`, `-crash-seq`, `-o`; expands `EXPAND_a_to_f`, copies input to output, SIGKILLs itself when required pass sequence occurs.
- Dependencies: `argparse`, `os`, `shutil`, `signal`.
- Integration role: stable test double for pipeline-reduction logic.
- Risks: parser for `-passes`/`-crash-seq` is simplistic and mirrors only the features needed by the tests.
- Study notes: it treats nested pass-manager parentheses as structure delimiters but only matches pass names in order.

## `sources/llvm-project/llvm/utils/reduce_pipeline_test/test.py`
- Purpose: unittest suite for `reduce_pipeline.py` using `fake_opt.py`.
- Important symbols/config: `getFinalPasses`, five tests covering minimal pass retention, edge ordering, expansion behavior, pruning empty pass managers, and `--dont-remove-empty-pm`.
- Dependencies: `subprocess`, `unittest`, sibling reducer and fake opt scripts.
- Integration role: regression tests for the reducer’s algorithmic behavior and output contract.
- Risks: hardcoded relative script paths assume execution from repository root or compatible cwd.
- Study notes: expected final output is parsed from the last stdout line, so reducer output format matters to tests.
