## `sources/llvm-project/llvm/utils/relative_lines.py`
- Purpose: rewrites absolute line-number references inside lit/FileCheck-style tests into relative forms like `%(line+N)` or `[[@LINE+N]]`, so tests survive source insertions.
- Key symbols/config: `--pattern` accepts repeated regexes compiled as byte patterns; `--near` limits conversions to nearby lines; `replace_one()` chooses lit vs FileCheck syntax by scanning the current line prefix for `RUN`/`DEFINE`; `replace_match()` reconstructs the whole regex match while replacing only captured groups.
- Dependencies / risks / study notes: uses `argparse`, `re`, raw binary file I/O; `line_number()` is dead code; the `UnicodeDecodeError` handler is ineffective for `open(..., "rb").read()`; `replace_match()` uses `global failures` even though `failures` is local to the per-file loop, which would break failure accounting; verbose logging prints `0` instead of the matched capture.

## `sources/llvm-project/llvm/utils/release/build-docs.sh`
- Purpose: release-manager shell script to configure, build, and package LLVM release documentation, including Sphinx HTML and Doxygen archives.
- Key symbols/config: `builddir=docs-build`; `-release` downloads a `llvm-project` tarball and builds from it, while `-srcdir` targets an existing checkout; `sphinx_targets` and `doxygen_targets` drive `ninja`; `package_doxygen()` renames generated HTML trees and compresses them as `.tar.xz`.
- Dependencies / risks / study notes: depends on `curl`, `cmake`, `ninja`, Sphinx, Doxygen, and release docs dependencies; paths are largely unquoted; `-no-sphinx` does not fully disable Sphinx because runtimes docs are still configured and built unconditionally; `doxygen_targets` references `$docs_target`, which is undefined in the visible script.

## `sources/llvm-project/llvm/utils/release/build_llvm_release.bat`
- Purpose: Windows release-packaging pipeline for LLVM installers and archives, including dependency bootstrapping, multi-stage builds, testing, packaging, and optional PGO.
- Key symbols/config: `common_cmake_flags` centralizes the release configuration; `do_build_32`, `do_build_64_common`, `do_build_libxml`, `do_build_zlib`, `do_build_zstd`, and `do_generate_profile` break the flow into stages; `--x86/--x64/--arm64`, `--skip-checkout`, `--local-python`, and `--force-msvc` control variants and toolchain choice.
- Dependencies / risks / study notes: requires Visual Studio, CMake, Ninja, 7-Zip, curl, Python, Perl, NSIS, and GNU-style helpers (`mv`, `head`) per comments; hardcodes Python 3.11 install locations unless `--local-python` is used; many tests are disabled for 32-bit builds; `LIT_FILTER_OUT` is declared but unused in the visible file; quoting is inconsistent, so spaces in paths are a recurring risk.

## `sources/llvm-project/llvm/utils/release/bump-version.py`
- Purpose: updates LLVM version metadata across multiple source files from one CLI entrypoint.
- Key symbols/config: base `Processor` class plus `CMakeProcessor`, `GNIProcessor`, `LitProcessor`, and `LibCXXProcessor`; `--rc` and `--git` alter `self.suffix`; `files_to_update` enumerates touched version files.
- Dependencies / risks / study notes: depends on `packaging.version`, `pathlib`, and regex rewriting of line-oriented config files; writes files back with normalized `\n`; `version_str()` is present but unused in visible code; correctness depends on target files still matching the expected textual patterns.

## `sources/llvm-project/llvm/utils/release/clear-release-notes.py`
- Purpose: resets release notes files to their corresponding `*Template.txt` contents when trunk versioning advances.
- Key symbols/config: `process_file()` maps `ReleaseNotes.rst/.md` to `<stem>Template.txt`; `files_to_update` lists the clang, clang-tools-extra, flang, lld, and llvm release-note paths.
- Dependencies / risks / study notes: minimal `argparse` + `pathlib` script; default source root is inferred from `__file__`; overwrites files unconditionally, so missing or stale templates are the main failure mode.

## `sources/llvm-project/llvm/utils/release/export.sh`
- Purpose: creates source tarballs for a tagged release or snapshot, optionally per subproject, plus metadata files describing release version, RC, and git revision.
- Key symbols/config: `projects` list enumerates subproject exports; `template_file()` expands `$PROJECT/$YYYYMMDD/$GIT_REF/$RELEASE/$RC`; `export_sources()` uses `git archive` for `llvm-project` and optionally downloads `test-suite`.
- Dependencies / risks / study notes: requires a local git checkout, `envsubst`, `xz`, `curl`, `tar`, and GNU grep with `-P`; snapshot mode derives the version from `cmake/Modules/LLVMVersion.cmake`; shell variables and paths are mostly unquoted; the usage text’s subproject filename preview is driven by current shell state and may not show anything useful by default.

## `sources/llvm-project/llvm/utils/release/findRegressions-nightly.py`
- Purpose: compares two nightly test logs and reports pass/fail regressions and timing-result disappearance/new-pass events.
- Key symbols/config: `parse()` consumes `TEST-(PASS|FAIL|RESULT...)` lines; globals `test`, `exectime`, `comptime`, `tp`, and `exp` define the expected metric names; `diffResults()` performs the old-vs-new comparison.
- Dependencies / risks / study notes: legacy Python style and brittle text parsing; local variable `test = {}` shadows the global `test` list inside `parse()`; the data-population loop appears wrong (`for k in test:` then `test[fname][k] = "NA"`), suggesting malformed result structures; best read as an old ad hoc release script, not a robust parser.

## `sources/llvm-project/llvm/utils/release/findRegressions-simple.py`
- Purpose: simpler regression checker for compile/exec pass states and runtime/compile-time deltas, with a hardcoded 5% timing regression threshold.
- Key symbols/config: `parse()` records `"compile state/time"` and `"exec state/time"` per test; `diffResults()` aggregates regressions, new passes, and removed tests before printing buckets.
- Dependencies / risks / study notes: uses bare regex parsing over log text and Python `math.isnan`; timing comparison only flags slowdowns above 5%; the `string.replace(...)` usage inside a debug print is a Python-2-era artifact; no formal test harness or structured output.

## `sources/llvm-project/llvm/utils/release/get-llvm-version.sh`
- Purpose: extracts LLVM major/minor/patch numbers from `LLVMVersion.cmake` and prints either one component or the full `X.Y.Z`.
- Key symbols/config: `--cmake-file` overrides the source CMake file; mutually exclusive `--major/--minor/--patch` choose a single field; the final extraction uses `grep` pipelines into shell variables `major`, `minor`, `patch`.
- Dependencies / risks / study notes: simple shell wrapper around `grep`; the `usage()` function contains malformed quoting in the visible file, which is likely a real syntax or formatting bug; uses backticks and unquoted expansions, so portability is weak.

## `sources/llvm-project/llvm/utils/release/github-upload-release.py`
- Purpose: manages GitHub releases for `llvm/llvm-project`: creating release pages, uploading assets, checking release-manager permissions, and revealing download links once matching assets exist.
- Key symbols/config: `release_links` is the core manifest of expected downloadable artifacts; `generate_download_links()` emits them hidden inside HTML comments; `create_release()`, `upload_files()`, and `uncomment_download_links()` implement the subcommands.
- Dependencies / risks / study notes: depends on PyGithub and GitHub tokens; message generation embeds policy/explanation text directly in the release body; correctness of link un-hiding depends on asset filenames exactly matching `release_links`; API property assumptions like `release.assets`, `release.body`, and `release.title` are a maintenance risk if PyGithub changes.

## `sources/llvm-project/llvm/utils/release/merge-release-pr.py`
- Purpose: validates and merges a PR into a release branch by checking PR metadata, rebasing it onto the target release branch, and optionally pushing both the rebased source branch and the release-branch update.
- Key symbols/config: `PRMerger` methods `load_pr_data()`, `validate_pr()`, `checkout_pr()`, `rebase_pr()`, `push_upstream()`, and `delete_local_branch()`; validations cover state, target branch prefix, approval, commit count, and status checks.
- Dependencies / risks / study notes: depends on `gh` CLI and git; assumes the PR source repo is `llvm-project` and rejects anything else; `delete_local_branch()` hardcodes `git switch main`; `rebase_pr()` force-pushes the source branch without `check=True`, so push failures could be missed.

## `sources/llvm-project/llvm/utils/release/merge-request.sh`
- Purpose: files Bugzilla merge requests for release-branch cherry-picks based on old revision numbers and a stable-release metabug.
- Key symbols/config: `-stable-version` selects a hardcoded `release_metabug`; repeated `-r` builds `rev_string`; `BUGZILLA_CMD` wraps the CLI; the final bug body includes the selected revisions and links to `reviews.llvm.org/rL...`.
- Dependencies / risks / study notes: tightly coupled to legacy LLVM infrastructure: `bugs.llvm.org`, SVN revision IDs, and `svn log`; hardcoded versions stop at `9.0`; `-project` is parsed but unused in the visible script; this looks historically useful but operationally stale.

## `sources/llvm-project/llvm/utils/release/test-release.sh`
- Purpose: end-to-end release-candidate tester that downloads source tarballs, performs 3-stage bootstrap builds, runs `check-all` and optionally test-suite, compares phase-2/phase-3 object files, and packages the result.
- Key symbols/config: many feature toggles (`do_rt`, `do_libs`, `do_openmp`, `do_mlir`, `do_flang`, etc.); `export_sources()`, `configure_llvmCore()`, `build_llvmCore()`, `test_llvmCore()`, `clean_RPATH()`, and `package_release()` drive the workflow; `projects` and `runtimes` are built from the enabled flags.
- Dependencies / risks / study notes: very large mutable shell script with many platform branches and external tool requirements (`cmake`, `make`/`ninja`, `chrpath`, `file`, `objdump`, Python venv, curl, tar/xz/gzip); extensive unquoted path handling; designed for release-manager workflows rather than generic CI; useful study point is the phased bootstrap model and optional CMake-cache shortcut.

## `sources/llvm-project/llvm/utils/remote-exec.py`
- Purpose: executes a locally built test binary or command on a remote host by copying dependencies over SSH/SCP, optionally codesigning executables first, then running in a temporary remote directory.
- Key symbols/config: `ssh()` and `scp()` construct transport commands; `--execdir` controls whether an entire directory is tarred and transferred; `--exec-pattern` identifies test-generated executables; `--codesign_identity` enables macOS codesigning before transfer.
- Dependencies / risks / study notes: depends on `ssh`, `scp`, `tar`, and optionally `xcrun codesign`; remote commands are concatenated into shell strings without robust escaping, so spaces/shell metacharacters in paths or env values are risky; the `finally` cleanup always attempts `rm -r` of the temp dir; `--env` defaults to `dict()` even though argparse produces a list here.

## `sources/llvm-project/llvm/utils/revert_checker.py`
- Purpose: detects commits that revert earlier commits “across” a given base ref, using commit-message heuristics and git ancestry checks.
- Key symbols/config: `_try_parse_reverts_from_commit_message()` extracts full SHA references, short `Revert <sha>` first-line forms, and `Reverts llvm/llvm-project#N`; `find_reverts()` is the main API; `Revert` namedtuple is the output model.
- Dependencies / risks / study notes: heavy dependency on git CLI behavior and commit-message conventions; PR-number-based detection lazily builds a PR-to-commit map with `_load_pr_commit_mappings()` and a configurable `max_pr_lookback`; false positives/negatives are explicitly expected for messy revert histories, but the ancestry checks filter obvious bad matches.

## `sources/llvm-project/llvm/utils/revert_checker_test.py`
- Purpose: integration-style tests for `revert_checker`, validating known historical edge cases directly against LLVM git history.
- Key symbols/config: `get_llvm_project_path()` resolves the repo root; `_SilencingFilter` captures logging noise; tests cover `_log_stream()`, non-commit revert targets, explicit SHA-based reverts, PR-based reverts, and `stop_at_sha`.
- Dependencies / risks / study notes: depends on the real repository and full history, so shallow clones or rewritten history would break it; good study value because it documents the intended semantics of “across” and the supported heuristics far better than the implementation alone.

## `sources/llvm-project/llvm/utils/rsp_bisect.py`
- Purpose: bisects path entries inside an `.rsp` file to find the first object/library whose version from an alternate build directory changes test behavior.
- Key symbols/config: `modify_rsp()` rewrites path-bearing entries after a threshold by prefixing `--other-rel-path`; `test_modified_rsp()` writes a temporary mutated rsp and runs the supplied test binary; `bisect()` performs the binary search over file positions.
- Dependencies / risks / study notes: assumes path-like entries are identified solely by containing `/`, so Windows-style paths are unsupported; the test is run as a single executable path with no args; the original rsp contents are restored in a `finally` block, which is important for reruns.

## `sources/llvm-project/llvm/utils/rsp_bisect_test/test.py`
- Purpose: self-checking harness for `rsp_bisect.py` that mutates a fixture rsp file and asserts both success/failure modes and emitted `.0/.1` outputs.
- Key symbols/config: `run_bisect()` invokes the bisect script with `test_script.py` or `test_script_inv.py`; the script covers empty rsp, non-path rsp, and multiple path-order permutations.
- Dependencies / risks / study notes: depends on executable shebangs and relative filesystem layout rather than a unit-test framework; useful primarily as an executable regression script that demonstrates expected rsp rewriting semantics.

## `sources/llvm-project/llvm/utils/rsp_bisect_test/test_script.py`
- Purpose: fixture “good/bad” test for rsp bisection that exits success only when the rsp contains `../Other/./foo`.
- Key symbols/config: reads the sibling `rsp` file, prints contents, checks for the hardcoded token, and exits `0` on success.
- Dependencies / risks / study notes: intentionally trivial and hardcoded; serves only as a polarity probe for the bisector.

## `sources/llvm-project/llvm/utils/rsp_bisect_test/test_script_inv.py`
- Purpose: inverse-polarity companion to `test_script.py`, used to confirm the bisector works regardless of whether success corresponds to exit `0` or exit `1`.
- Key symbols/config: same `rsp` read path and token check, but exits `1` when the token is present and `0` otherwise.
- Dependencies / risks / study notes: same minimal fixture role; verifies the bisector only needs differing outcomes, not a fixed “pass means zero” convention.

## `sources/llvm-project/llvm/utils/schedcover.py`
- Purpose: converts `llvm-tblgen --gen-subtarget --debug-only=subtarget-emitter` output into a CSV-like coverage table of instruction scheduling resources per model.
- Key symbols/config: global `table`, `models`, and optional regex `filt`; `machineModelCover()` matches five scheduling-related line shapes and records defaults, processor-specific mappings, and itineraries; `display()` orders `itinerary` and `default` first.
- Dependencies / risks / study notes: line-format regexes are tightly coupled to a specific debug stream; uses global mutable state and Python-2-style top-level execution; helpful as a postprocessing tool for schedule-model auditing, not as stable library code.

## `sources/llvm-project/llvm/utils/shuffle_fuzz.py`
- Purpose: generates LLVM IR fuzz tests for `shufflevector`, symbolically tracks expected lane mappings, and emits a `main` that traps if compiled code produces the wrong result.
- Key symbols/config: options constrain seed, shuffle-tree height, blends, vector bit-width, element type, and triple; `undef_prob` biases shuffle masks so deep trees still preserve enough defined lanes; emitted IR includes `@test`, `@test_wrapper`, error strings, and a checking `@main`.
- Dependencies / risks / study notes: no direct LLVM dependency at generation time beyond output format knowledge; intended to pipe into external compile/run workflows; the study value is the symbolic shuffle evaluation and the explicit bias math for undef-lane generation.

## `sources/llvm-project/llvm/utils/shuffle_select_fuzz_tester.py`
- Purpose: generates fuzz IR for random trees of `shufflevector` plus optional `select`/zero-merge operations, again with a runtime checker that traps on mismatches.
- Key symbols/config: small IR model classes `Type`, `Value`, `Instruction`, `ShufInstr`, and `SelectInstr`; probabilities `SHUF_UNDEF_POS`, `SEL_UNDEF_POS`, `ADD_SEL_POS`, and `MERGE_SEL_POS` control generator shape; `gen_insts()` reduces a list of inputs to one result value.
- Dependencies / risks / study notes: generator correctness depends on Python-side `calc_value()` matching LLVM semantics; emits direct `icmp`/`fcmp` checks on scalar extracts; useful study point is how it models both shuffle and select as lane-wise symbolic transforms.

## `sources/llvm-project/llvm/utils/sort_includes.py`
- Purpose: rewrites the topmost include block of a source file into LLVM-style groups, mainly sorting `llvm/...` and related headers.
- Key symbols/config: `sort_includes()` skips `INPUTS/` and `test/` paths plus non-C/C++-ish extensions; it classifies includes into API, local, subproject, LLVM, and system buckets, then rewrites the block.
- Dependencies / risks / study notes: intentionally narrow and conservative, but still lossy: it deduplicates headers with `set()`, drops blank-line grouping/comments inside the include block, and only handles the first block; good as a cleanup helper, not a semantics-aware formatter.

## `sources/llvm-project/llvm/utils/split-file/CMakeLists.txt`
- Purpose: CMake definition for the `split-file` utility.
- Key symbols/config: `LLVM_LINK_COMPONENTS` contains only `Support`; `add_llvm_utility(split-file split-file.cpp)` builds the executable.
- Dependencies / risks / study notes: minimal build glue; the visible integration point is that `split-file.cpp` relies only on LLVM Support-layer components.

## `sources/llvm-project/llvm/utils/split-file/split-file.cpp`
- Purpose: splits one input file into multiple output files using separators like `--- part` or `//--- part`, optionally preserving original line numbers via leading blank lines.
- Key symbols/config: CLI options `input`, `output`, `leading-lines`, and `no-leading-lines`; `Part` stores byte spans plus `leadingLines`; `handle()` scans with `line_iterator`, validates part names, then writes each part using `ToolOutputFile`.
- Dependencies / risks / study notes: built on LLVM Support APIs (`MemoryBuffer`, `CommandLine`, `FileSystem`, `ToolOutputFile`, `WithColor`); `DenseMap` iteration makes output creation order unspecified; `noLeadingLines` is declared but unused in visible logic; output path deletion is fairly aggressive to ensure a directory can be created.

## `sources/llvm-project/llvm/utils/sysroot.py`
- Purpose: creates a “fake” sysroot that points at local SDK/install trees and prints the matching CMake flags to use it.
- Key symbols/config: only subcommand is `make-fake --out-dir`; Windows mode creates junctions for Windows SDK, VC, and DIA SDK; Darwin mode symlinks resolved SDK paths from `xcrun`; other platforms symlink `/`.
- Dependencies / risks / study notes: depends on platform tools/environment like `vswhere`, `mklink`, and `xcrun`; assumes the output directory does not already exist; useful as build-environment glue, especially for compiler-rt and cross-ish local builds.

## `sources/llvm-project/llvm/utils/testgen/mc-bundling-x86-gen.py`
- Purpose: auto-generates an exhaustive x86 MC test for bundle-lock alignment and optional `align_to_end` behavior.
- Key symbols/config: `BUNDLE_SIZE_POW2=4` drives `.bundle_align_mode`; `generate()` iterates every instruction length and offset within a bundle, emits `.bundle_lock` sequences, and generates matching FileCheck lines.
- Dependencies / risks / study notes: standalone Python generator with no LLVM imports; the emitted checks encode the expected NOP padding logic directly, so maintenance means regenerating when MC semantics change.

## `sources/llvm-project/llvm/utils/textmate/tablegen.json`
- Purpose: TextMate grammar for TableGen syntax highlighting.
- Key symbols/config: top-level `patterns` include comments, preprocessor, strings, integers, builtin types, keywords, classes, defs, and values; the `repository` defines named regex groups like `bang_operators`, `record_body`, and `types`.
- Dependencies / risks / study notes: pure editor grammar, not compiler logic; regex scopes are expressive but fragile, especially around recursive `values` and preprocessor handling; useful study point is which TableGen constructs the LLVM editors consider semantically distinct.

## `sources/llvm-project/llvm/utils/unicode-case-fold.py`
- Purpose: downloads/parses Unicode case-folding data and emits a compressed C++ implementation of simple case folding.
- Key symbols/config: `mappings()` filters only `C` and `S` status entries; `dump_block()` groups mappings by constant shift/stride and emits optimized tests, including special cases like `C | 1`; final output is `llvm::sys::unicode::foldCharSimple`.
- Dependencies / risks / study notes: depends on a URL argument and `urllib.request.urlopen`; only simple folding is generated, not full/Turkish-specific mappings; the compression logic is the main study target, since it turns a flat mapping list into branch/range-based generated code.

## `sources/llvm-project/llvm/utils/update_analyze_test_checks.py`
- Purpose: regenerates FileCheck assertions for `opt` analysis tests by re-running the tool and synthesizing checks from analysis output.
- Key symbols/config: parses RUN lines into `(check_prefixes, opt_args)`; uses `common.FunctionTestBuilder`; `regex_map` selects among normal analysis output, loop-pass debug output, and VPlan output; `common.add_analyze_checks()` inserts the checks back into the file.
- Dependencies / risks / study notes: depends on `UpdateTestChecks.common` and an `opt` binary; output detection is heuristic substring splitting; VPlan intentionally disables body scrubbing to preserve alignment; this is maintenance tooling, so breakage usually follows output-format drift.

## `sources/llvm-project/llvm/utils/update_any_test_checks.py`
- Purpose: bulk dispatcher that finds the right `update_*_test_checks.py` script from a test file’s autogenerated-note header and runs it, optionally in parallel.
- Key symbols/config: `RE_ASSERTIONS` extracts the updater name from the first line; `expand_listfile_args()` supports `@file` argument expansion; `run_utc_tool()` executes child updaters; `utc_lit_plugin()` exposes similar logic to lit.
- Dependencies / risks / study notes: depends on existing autogenerated headers and filesystem tool discovery; first-line-only scanning means manually edited headers can disable updates; concurrency is simple thread-level process launching with no coordination beyond result collection.

## `sources/llvm-project/llvm/utils/update_cc_test_checks.py`
- Purpose: regenerates LLVM IR FileCheck assertions for C/C++ Clang tests, including mapping source functions to emitted mangled IR names using Clang’s JSON AST.
- Key symbols/config: `SUBST` expands `%clang`, `%clang_cc1`, and `%clangxx`; `get_line2func_list()` parses AST JSON to map source lines to functions; `update_test()` parses RUN lines, invokes clang/optional opt, builds function/global/TBAA dictionaries, and reinserts checks.
- Dependencies / risks / study notes: depends on clang, optionally opt, and `UpdateTestChecks.common`; this is a heuristic-heavy updater because generated functions, templates, globals prefixes, and extra pipelines all affect mapping; good study point is how it reconciles source-level declarations with emitted IR check labels.

## `sources/llvm-project/llvm/utils/update_givaluetracking_test_checks.py`
- Purpose: regenerates MIR FileCheck assertions for GlobalISel KnownBits/SignBits analysis output.
- Key symbols/config: `VT_FUNCTION_RE` matches per-function value-tracking dumps; RUN lines must invoke `llc`; `.mir` inputs automatically gain `-x mir`; `mir.add_mir_checks()` writes the final check blocks.
- Dependencies / risks / study notes: depends on `llc`, `UpdateTestChecks.common`, and `UpdateTestChecks.mir`; extraction is format-sensitive because it keys off textual `KnownBits:` and `SignBits:` lines; narrower than the generic MIR updater, but specialized for this analysis pass.
