## `sources/llvm-project/clang/utils/TableGen/SveEmitter.cpp`
Purpose: Clang TableGen backend for ARM SVE/SME ACLE generation. It turns `Inst` records plus enum-like TableGen defs (`EltType`, `FlagType`, `MergeType`, `ImmCheckType`, etc.) into headers (`arm_sve.h`, `arm_sme.h`), builtin tables, LLVM intrinsic maps, range-check tables, JSON manifests, and streaming/ZA state metadata.

Important symbols/configuration:
- `SVEType` is the core type decoder. `applyTypespec()` interprets compact type-spec strings; `applyModifier()` mutates scalar/vector/pointer/immediate shape; `builtin_str()` emits Clang builtin encodings; `str()` emits C-facing typedef names.
- `Intrinsic` models one instantiated builtin variant. It handles overload mangling (`ClassS` vs `ClassG`), template replacement in names (`{d}`, `{0}`...), guard formatting, FPMR tagging, splat detection, and declaration emission.
- `SVEEmitter` owns TableGen record lookups, flag encoding, and all output modes. `Reinterprets` hardcodes the cross-product source/target reinterpret families.

Dependencies/integration:
- Reads only TableGen `RecordKeeper` data; depends on LLVM TableGen utilities, `AArch64ImmCheck.h`, `StringToOffsetTable`, and Clang consumers that include generated `.inc`/`.json`/headers.
- `createBuiltins*`, `createCodeGenMap`, `createRangeChecks`, `createStreamingAttrs`, and `createBuiltinZAState` feed Clang Sema/CodeGen builtin dispatch.
- `EmitSve*`/`EmitSme*` functions are the backend entrypoints called from `TableGen.cpp`.

Risks:
- The type/prototype encoding is dense and brittle; adding new modifier chars requires coordinated changes across `applyModifier`, `getProtoModifier`, splat handling, mangling, and range-check logic.
- `SetsFPMR` is assigned per loop iteration in `Intrinsic` construction rather than ORed, so only the last parsed type controls the final `_fpm` suffix/flag.
- Several paths rely on `llvm_unreachable`/`assert`, so malformed TableGen records fail hard rather than degrading gracefully.
- `createBuiltinsJSON()` is reused for SME too; that is intentional here, but any future divergence between SVE/SME JSON formats must be handled explicitly.

Study notes:
- Read this together with `arm_sve.td`/`arm_sme.td` to understand the prototype mini-language.
- The generated JSON is directly consumed by `aarch64_builtins_test_generator.py`, so the `"builtin"` string format and imm-check pseudo-types are part of a cross-tool contract.

## `sources/llvm-project/clang/utils/TableGen/TableGen.cpp`
Purpose: top-level `clang-tblgen` driver. It defines the `-gen-*` action space and dispatches each selected action to the corresponding backend emitter.

Important symbols/configuration:
- `enum ActionType` is the authoritative list of supported Clang TableGen backends.
- `cl::opt<ActionType> Action` binds CLI spellings like `gen-arm-sve-header`, `gen-arm-sme-builtins-json`, etc.
- `ClangTableGenMain()` is a large switch from `Action` to `Emit*` backend functions.
- `main()` wraps LLVM’s `TableGenMain`, sets stack traces/signal handlers, and disables LeakSanitizer when ASan is enabled.

Dependencies/integration:
- Depends on `TableGenBackends.h` declarations and LLVM command-line/TableGen runtime.
- This is the integration point that makes `SveEmitter.cpp` reachable from the build via actions like `gen-arm-sve-builtins`.

Risks:
- Action list duplication is manual: enum, CLI option table, and switch must stay synchronized.
- Several descriptions have minor typos; harmless functionally, but easy to miss when adding new actions.

Study notes:
- For a new backend, this file is the registration site: add enum value, CLI `clEnumValN`, and switch arm.
- SVE/SME-related actions here directly correspond to the `EmitSve*`/`EmitSme*` functions in `SveEmitter.cpp`.

## `sources/llvm-project/clang/utils/TableGen/TableGenBackends.h`
Purpose: central declaration header for all Clang TableGen backend entrypoints.

Important symbols/configuration:
- Declares every `Emit*` function consumed by `TableGen.cpp`, including `EmitSveHeader`, `EmitSveBuiltinsJSON`, `EmitSmeBuiltinZAState`, etc.
- Uses forward declarations for `llvm::raw_ostream` and `llvm::RecordKeeper` to avoid heavy includes.

Dependencies/integration:
- Sits between backend implementations and the top-level driver.
- ABI-wise this is just C++ source-level coupling, but it is the compile-time contract for all generators.

Risks:
- Signature drift between declarations and implementations will break builds immediately.
- The file is long and manually maintained; omissions are easy when adding a backend.

Study notes:
- When tracing a generator, start from its declaration here, then find the implementation and its `TableGen.cpp` dispatcher case.

## `sources/llvm-project/clang/utils/TestUtils/deep-stack.py`
Purpose: emits a synthetic C file `t.c` containing an extremely deep nested call expression to stress parser/AST recursion depth.

Important symbols/configuration:
- `pcall(f, N)` recursively prints nested `f(` ... `)` structure.
- `main()` writes a trivial `int f(int n)` plus `int t()` returning the 10,000-deep nested call.
- `sys.setrecursionlimit(100000)` prevents Python recursion failure during generation.

Dependencies/integration:
- Standalone utility; no repo-local imports.
- Intended for generating stress-test input rather than being part of build tooling.

Risks:
- Hardcoded output filename `t.c` and depth `10000`.
- Can generate extremely large/deep source that may hang or crash downstream tools by design.

Study notes:
- This is input generation, not a test harness. The interesting behavior happens in whichever compiler/parsing test consumes `t.c`.

## `sources/llvm-project/clang/utils/TestUtils/pch-test.pl`
Purpose: brute-force precompiled-header smoke tester for Clang test files.

Important symbols/configuration:
- `testfiles($suffix, $language)` scans `test/*/*.$suffix`, syntax-checks each file, emits a PCH with `clang -cc1 -emit-pch`, then reloads it with `-include-pch -ast-dump`.
- Tracks `passed`, `failed`, `skipped`; skipped means the source was not directly compilable.
- Handles SIGINT specially via `POSIX::SIGINT`.

Dependencies/integration:
- Assumes execution from the Clang source directory and `clang` available in `PATH`.
- Works directly against the test tree and generated `.pch` side files.

Risks:
- Uses backticked `ls test/*/*.$suffix`, so it is shell-dependent and brittle for unusual filenames.
- Hardcodes the older `test/*/*` layout and direct `clang -cc1` invocation.
- Writes temporary `.pch` next to test sources.

Study notes:
- This is a coarse regression aid, not lit-integrated test logic.
- Useful for understanding legacy PCH validation workflows around direct `-cc1` use.

## `sources/llvm-project/clang/utils/VtableTest/gen.cc`
Purpose: random C++ testcase generator for vtable/object-layout/dynamic-cast behavior.

Important symbols/configuration:
- Global knobs (`N_FIELDS`, `N_FUNCS`, `FUNCSPACING`, `N_STRUCTS`, `N_BASES`, `COVARIANT`) shape testcase size and inheritance complexity.
- `base_present`, `ret_types`, `final_override` track inheritance reachability, covariant return resolution, and final overriders.
- `gs(int s)` emits one class/struct definition with random bases, fields, virtuals, constructors, destructors, and layout checks via `mix(...)`.
- `main()` seeds PRNG, emits helper functions, generates `s1..sN`, then prints final checksum code.

Dependencies/integration:
- Standalone generator; output is C++ source sent to stdout.
- Designed for ABI/vtable stress rather than compiler frontend semantics alone.

Risks:
- Uses legacy C library random APIs and global mutable state.
- Output is nondeterministic unless seed is provided.
- `main` lacks an explicit return type in C++ source style; accepted by older compilers, questionable in modern strict modes.
- Covariant mode exists but is effectively disabled by `COVARIANT 0`; enabling it touches subtle override logic.

Study notes:
- The generated program self-checks layout/dispatch by accumulating a checksum in `sum`.
- The comments marked `PARAM:` identify the probabilistic structure knobs worth changing for targeted stress.

## `sources/llvm-project/clang/utils/aarch64_builtins_test_generator.py`
Purpose: generates C sema tests for SVE/SME builtins from the JSON manifest emitted by `SveEmitter.cpp`.

Important symbols/configuration:
- `Mode` chooses `arm_sve.h` vs `arm_sme.h`.
- `BuiltinContext` groups builtins by `guard`, `streaming_guard`, and `flags`.
- `parse_builtin_declaration()` extracts function name and parameter types from manifest strings like `svint16_t foo(...);`.
- `LITERAL_TYPES_MAP` supplies legal literal arguments for imm-check pseudo-types and enums.
- `expand_feature_guard()` parses the limited guard grammar: `,` as AND, `|` as OR, parentheses only for OR groups.
- `emit_streaming_guard_run_lines()` and `emit_streaming_guard_function()` build `// RUN:` lines and annotated call sites for expected diagnostics.
- Only `--gen-streaming-guard-tests` is implemented; other generation modes error out.

Dependencies/integration:
- Consumes the JSON schema produced by `createBuiltinsJSON()`.
- Emits lit-style `.c` files with `%clang_cc1`, AArch64 triple, and `arm_sve.h`/`arm_sme.h` includes.

Risks:
- Declaration parsing is intentionally narrow; unusual declarators would break `FUNC_RE`.
- Guard parsing is not a full expression parser; it assumes the specific serialization format emitted by the backend.
- `make_arg_for_type()` only understands a curated set of literal/immediate pseudo-types.
- If the JSON emitter changes parameter spelling or flag vocabulary, this script must change in lockstep.

Study notes:
- The script’s most important contract is with JSON `"builtin"` strings and flag names like `streaming-only`, `feature-dependent`, `requires-za`, `requires-zt`.
- Good place to study how streaming/non-streaming diagnostics are expected to behave in Clang Sema.

## `sources/llvm-project/clang/utils/analyze_safe_buffer_debug_notes.py`
Purpose: reads `==>`-separated debug-note chains from stdin and prints an aggregated prefix tree.

Important symbols/configuration:
- `Trie` stores `name`, ordered `children`, and occurrence `count`.
- `add()` increments child counts or creates nodes.
- `print(depth)` renders an ASCII tree with counts.
- Main loop splits each input line on `==>`, trims tokens, and inserts them under global `Root`.

Dependencies/integration:
- Standalone script; only stdlib.
- Likely intended for post-processing repeated safe-buffer debug traces.

Risks:
- No input validation; empty segments become trie nodes.
- Output order is insertion order because `OrderedDict` is used.

Study notes:
- This is a simple frequency aggregation tool; semantic meaning comes entirely from the producer of the `==>`-formatted lines.

## `sources/llvm-project/clang/utils/analyzer/CmpRuns.py`
Purpose: compares two static analyzer result sets, primarily plist diagnostics, and optionally their embedded statistics.

Important symbols/configuration:
- `ResultsDirectory`, `SingleRunInfo`, `AnalysisRun`, `AnalysisReport`, `AnalysisDiagnostic` model runs and diagnostics.
- `AnalysisDiagnostic.get_issue_identifier()` hashes a diagnostic by file/context/content hash, which is the strict identity key.
- `compare_results()` groups diagnostics by location, matches exact identifiers first, then “similar” diagnostics by shared key fields, and classifies added/removed/modified reports.
- `derive_stats()` and `compare_stats()` aggregate plist statistics plus diagnostic path lengths.
- `dump_scan_build_results_diff()` is the main reporting entrypoint used by SATest.

Dependencies/integration:
- Consumes scan-build plist output, optionally HTML report filenames and embedded JSON statistics.
- Imported by `SATest.py` and `SATestBuild.py`.

Risks:
- Similarity matching is location-local and quadratic within each location bucket; usually acceptable because buckets are small.
- `__eq__`/`__hash__` are based solely on issue identifier, so different diagnostics that collide on that identifier compare equal.
- Data format assumptions are explicit; plist schema drift can break parsing.

Study notes:
- The distinction between exact match, modified, and location-only presence is core to the SATest regression model.
- Histogram support is optional and requires `matplotlib`.

## `sources/llvm-project/clang/utils/analyzer/ProjectMap.py`
Purpose: loads, validates, manipulates, and saves the analyzer project registry (`projects.json`).

Important symbols/configuration:
- `DownloadType`: `git`, `zip`, `script`.
- `Size`: analysis-time classification enum with `from_str()` for CLI filtering.
- `ProjectInfo`: immutable project descriptor with `with_fields()` helper.
- `ProjectMap`: resolves default map path, loads JSON, validates required fields, and serializes back while omitting default-valued fields.

Dependencies/integration:
- Used by SATest subcommands for project selection, adding projects, and updating references.
- Git projects require extra `origin` and `commit` fields.

Risks:
- `_parse_project()` types are lightly validated; JSON shape errors surface late.
- Error message typo in `_get_git_params()` (`Profect`).
- Saving omits defaults intentionally, so serialized JSON depends on `NamedTuple` defaults.

Study notes:
- `Size.UNSPECIFIED` is intentionally ordered last so `project.size <= max_size` filters it out for bounded selections.

## `sources/llvm-project/clang/utils/analyzer/SATest.py`
Purpose: CLI front-end for the static analyzer qualification system.

Important symbols/configuration:
- Subcommands: `add`, `build`, `compare`, `update`, `docker`, `benchmark`, and benchmark `compare`.
- `get_projects()` loads `ProjectMap`, optionally filters by explicit project list and `--max-size`, and force-enables explicitly requested projects.
- `compare()` delegates to `CmpRuns.dump_scan_build_results_diff`.
- `docker()` wraps containerized execution via helper functions in the same file.

Dependencies/integration:
- Orchestrates `SATestAdd`, `SATestBuild`, `SATestUpdateDiffs`, `SATestBenchmark`, `CmpRuns`, and `ProjectMap`.
- `entrypoint.py` in the docker image ends up invoking this script.

Risks:
- Subcommand handlers are imported lazily; missing dependencies fail at runtime.
- Docker helpers use `shell=True` with formatted strings and assume specific volume layouts.
- `args.func(parser, args)` assumes a subcommand was provided.

Study notes:
- This is the user-facing entrypoint for analyzer regression workflows; most other analyzer scripts are libraries behind it.

## `sources/llvm-project/clang/utils/analyzer/SATestAdd.py`
Purpose: adds a new analyzer test project by building its reference results and inserting it into the project map if absent.

Important symbols/configuration:
- `add_new_project(project)` creates `SATestBuild.TestInfo(..., is_reference_build=True)`, runs a `ProjectTester`, then appends to `ProjectMap` unless the name already exists.
- `is_existing_project()` checks uniqueness by project name only.

Dependencies/integration:
- Uses `SATestBuild` for actual build/reference generation and `ProjectMap` for persistence.
- Intended to be driven only through `SATest.py add`.

Risks:
- Existing projects silently regenerate reference output rather than rejecting duplicates.
- Assumes project directory already exists and contains required analyzer scripts/assets.

Study notes:
- This script is minimal glue; the real semantics of “adding” live in the project directory conventions enforced by `SATestBuild`.

## `sources/llvm-project/clang/utils/analyzer/SATestBenchmark.py`
Purpose: benchmarking support for analyzer qualification runs, measuring time and peak memory across repeated project builds and plotting comparisons.

Important symbols/configuration:
- `Benchmark.run()` executes `_benchmark_project()` for each project and stores concatenated CSV output.
- `_benchmark_project()` uses `ProjectTester.build()` repeatedly and records `time`, `memory`, `iteration`, `project`.
- `compare()` loads two CSVs, intersects project sets, normalizes by old-project means, and plots side-by-side seaborn boxplots.
- `_normalize_key()` creates columns like `normalized time`.

Dependencies/integration:
- Uses `SATestBuild.ProjectTester`, `SATestUtils`, `ProjectMap.ProjectInfo`, plus external `pandas`, `matplotlib`, `seaborn`.
- Reached from `SATest.py benchmark`.

Risks:
- `_benchmark_project()` returns `None` for disabled projects despite declared `DataFrame` return type; `pd.concat(results, ...)` will fail if disabled projects are present.
- Normalization uses means from the old run only; that is intentional for relative comparison, but worth noticing.
- Heavy external Python deps are mandatory for plotting.

Study notes:
- This layer measures whole-project analyzer runs, not individual diagnostics.
- The plotted metrics are relative-to-old, so values around `1.0` mean unchanged.

## `sources/llvm-project/clang/utils/analyzer/SATestBuild.py`
Purpose: main implementation of static analyzer regression testing: acquire project sources, patch them, run scan-build or direct analysis, normalize outputs, and compare against references.

Important symbols/configuration:
- Global config defines script names (`download_project.sh`, `cleanup_run_static_analyzer.sh`, `run_static_analyzer.cmd`), directory names (`CachedSource`, `PatchedSource`, `ScanBuildResults`, `RefScanBuildResults`), default checker set, and job parallelism (`MAX_JOBS`).
- `TestInfo` packages per-project execution settings.
- `RegressionTester` runs projects serially or via worker threads.
- `ProjectTester` owns the project lifecycle: `test()`, `build()`, `scan_build()`, `analyze_preprocessed()`, source download/patching, and config generation.
- Utility functions handle result validation, reference normalization, diffing, log cleanup, and empty plist/folder removal.

Dependencies/integration:
- Core dependencies: `CmpRuns`, `SATestUtils`, `ProjectMap`, `plistlib`, `patch`, `git`, `scan-build`, `clang`, project-local scripts.
- `SATest.py` uses this as its main engine; `SATestAdd.py`, `SATestBenchmark.py`, and `SATestUpdateDiffs.py` reuse pieces.

Risks:
- Extensive `shell=True` subprocess usage with formatted strings; practical here but shell-sensitive.
- Many failure paths call `sys.exit`, making library-style reuse harder.
- `check_build()` treats analyzer failures as fatal and dumps only the first few logs.
- `normalize_reference_results()` strips `clang_version` and HTML paths from references, which is necessary for stable diffs but can hide environment drift.
- Threaded execution depends on thread-local loggers; exceptions inside worker threads set a failure flag and re-raise.

Study notes:
- The two project modes matter: mode `1` uses scan-build command files, other modes analyze preprocessed files directly.
- The reference-vs-new comparison contract is largely encoded through `CmpRuns` plus path normalization here.

## `sources/llvm-project/clang/utils/analyzer/SATestUpdateDiffs.py`
Purpose: replaces stored reference analyzer results with the newest generated results.

Important symbols/configuration:
- `update_reference_results(project, git=False)` computes reference/new result paths through `ProjectTester`, removes old references, copies new results over, reruns cleanup/normalization, and optionally stages changes with git.
- Internal `run_cmd()` logs `git rm`/`git add` activity when `Verbose` is enabled.

Dependencies/integration:
- Uses `SATestBuild` helpers heavily and `ProjectMap` when called from `SATest.py update`.

Risks:
- Assumes a fresh non-reference build already exists; otherwise it skips the project.
- `os.makedirs(build_log_dir)` is called without `exist_ok=True`, so preexisting log dirs can raise.
- `shutil.rmtree(ref_results_path)` runs regardless of `git rm` success if the path exists.

Study notes:
- This script updates only result artifacts, not project definitions.
- The normalization/cleanup step keeps reference results comparable and path-stable.

## `sources/llvm-project/clang/utils/analyzer/SATestUtils.py`
Purpose: shared utility helpers for analyzer regression scripts.

Important symbols/configuration:
- `which()` resolves executables from `PATH`.
- File helpers: `has_no_extension()`, `is_valid_single_input_file()`.
- Formatting helpers: `time_to_str()`, `memory_to_str()`; the latter optionally uses `humanize`.
- `check_and_measure_call()` wraps subprocess execution and, when `psutil` is installed, polls descendant RSS to estimate peak memory.
- `run_script()` chmods and executes project-local scripts, logging failures.
- `is_comment_csv_line()` recognizes `#`-commented CSV rows.

Dependencies/integration:
- Shared by `SATestBuild.py` and benchmarking code.
- External optional deps: `psutil`, `humanize`.

Risks:
- `which()` checks existence, not executability.
- Peak memory is sampled every 0.5s, so short spikes can be missed.
- `run_script()` mutates execute bits on the target script and exits the process on failure.

Study notes:
- `check_and_measure_call()` is the abstraction that makes benchmark and build timing consistent across the analyzer tooling.

## `sources/llvm-project/clang/utils/analyzer/SumTimerInfo.py`
Purpose: parses analyzer timing/statistics text output and prints aggregate totals.

Important symbols/configuration:
- Scans one input file for specific human-readable substrings such as `Analyzer total time`, `warning(s) generated`, `The # of steps executed`, etc.
- Aggregates counts, maxima, and totals, then prints a plain-text summary.

Dependencies/integration:
- Standalone parser for scan-build/analyzer logs; no internal imports.

Risks:
- Parsing is fragile because it depends on exact output phrasing and token positions (`s[6]`, `s[0]`).
- Uses manual file handling without context manager.
- Mixed-stat parsing assumes all relevant stats appear in a single log format.

Study notes:
- This is a quick reporting script, not a schema-driven parser. Any wording change in analyzer output can silently skew results.

## `sources/llvm-project/clang/utils/analyzer/entrypoint.py`
Purpose: docker/container entrypoint for the analyzer regression environment.

Important symbols/configuration:
- `parse_arguments()` supports `--wait`, `--build-llvm`, `--build-llvm-only`, and repeated `-D` CMake definitions.
- `build_llvm()` conditionally runs `cmake` then `ninja install`.
- `CMAKE_COMMAND` configures a Release Ninja build for LLVM+Clang with static analyzer enabled and installs into `/analyzer`.
- `test(args)` changes to `/projects` and delegates to `/scripts/SATest.py`.

Dependencies/integration:
- Pairs with `SATest.py docker` volume conventions: `/llvm-project`, `/build`, `/analyzer`, `/scripts`, `/projects`.
- Uses plain subprocess shell calls inside the container.

Risks:
- `cmake()` concatenates `CMAKE_COMMAND + " ".join(cmake_options)` without an extra space before joined options; extra `-D` args will glue to the previous token.
- Assumes `/build` contents and `build.ninja` presence are the only signal for reconfiguration.
- `test()` shells out with raw joined args.

Study notes:
- This is infrastructure glue, not analyzer logic.
- The `--wait` mode exists purely to keep the container alive for interactive `docker exec` sessions.
