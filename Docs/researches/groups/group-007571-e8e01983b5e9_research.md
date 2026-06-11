## `sources/perfetto/tools/git_update_stack.py`
- Purpose: CLI to update a branch “stack segment” by merging each branch’s recorded parent into the branch, walking parent-first over `target + ancestors + descendants`.
- Important symbols: `get_stack_branches_ordered(...)` determines merge order; `get_branch_parent(...)` finds merge source; `get_worktree_branches()` decides whether to merge inside a linked worktree or by `git checkout`; `MAINLINE_BRANCHES` bounds stack discovery.
- Dependencies/integration: thin orchestration over `python.tools.git_utils`; relies on `run_git_command` raising `SystemExit` for merge failures and on local branch metadata being available.
- Risks/study notes: branch switching is stateful and only partially restored on failure; merges are real non-dry-run operations; unused imports (`Set`, `Deque`, `deque`) suggest earlier traversal logic was simplified; conflict handling differs slightly between worktree and non-worktree paths.

## `sources/perfetto/tools/gn_utils.py`
- Purpose: shared GN/Ninja introspection layer used to generate and analyze build descriptions, generated headers, target dependency structure, and ODR-risk conditions.
- Important symbols/config: `_tool_path()` routes through `tools/run_buildtools_binary.py`; `prepare_out_directory`, `load_build_description`, `BuildDescription`, and `create_build_descriptions` manage temporary GN outputs; `compute_source_dependencies()` parses `ninja -t deps`; `check_or_commit_generated_files()` implements “check vs overwrite” workflows.
- Core model: `GnParser.Target` normalizes GN JSON into richer target objects, including propagated `cflags/defines/include_dirs/ldflags`, proto classification (`proto`, `protozero`, `ipc`, `descriptor`, `source_set`), action metadata, linker-unit boundaries, and third-party `//gn:*` dependency cutoffs.
- Integration role: this is build-graph glue for generators/exporters targeting other build systems, especially where GN `source_set` semantics must be emulated outside GN.
- Risks/study notes: behavior is heavily convention-driven (`*_gen` naming, metadata keys, action arg shapes, `//gn` remapping); many assertions abort on unexpected GN shapes; `ODRChecker` only ignores configured targets and treats non-header-only repeated source-set reachability as fatal; correctness depends on GN JSON schema stability.

## `sources/perfetto/tools/measure_tp_performance.py`
- Purpose: benchmarks trace ingestion in `trace_processor_shell` and captures heap profiles via `heapprofd`.
- Important symbols: `REGEX` extracts “Trace loaded: X MB in Ys (Z MB/s)”; `run_tp_until_ingestion()` waits on stderr until that line appears; `heap_profile_run()` records “max” and “resting” traces; `regular_run()` sums anonymous mappings via `psutil`.
- Dependencies/integration: expects built binaries in `--out` (`traced`, `perfetto`, `trace_processor_shell`, preload library) plus `tools/heap_profile`; uses environment variables like `TRACE_PROCESSOR_NO_MMAP` and `PERFETTO_HEAPPROFD_BLOCKING_INIT`.
- Risks/study notes: `run_tp_until_ingestion()` returns `match[2]` even if no regex match occurred, so early child exit can cause a crash; memory measurement is Linux/process-map specific; `killall` use is blunt; no timeout if stderr stalls.

## `sources/perfetto/tools/print_descriptor.py`
- Purpose: reads a binary `FileDescriptorSet` protobuf and prints its text-format representation.
- Important symbols: uses `google.protobuf.descriptor_pb2.FileDescriptorSet` and `MergeFromString`.
- Dependencies/integration: standalone inspection helper for generated `.descriptor` artifacts.
- Risks/study notes: no validation/error handling around parse failures; output shape is protobuf text format from the Python runtime, not a custom stable formatter.

## `sources/perfetto/tools/protoc_helper.py`
- Purpose: convenience wrapper around `protoc --encode/--decode` for Perfetto trace-related protos.
- Important symbols/config: positional `encode_or_decode`; `--proto_name` defaults to `TraceConfig`; hardcoded proto inputs are `trace_config.proto` and `trace.proto`; type name is assembled as `perfetto.protos.<ProtoName>`.
- Dependencies/integration: depends on external `protoc` and repository proto layout under `protos/perfetto/...`; stdin/stdout defaults make it shell-pipeline friendly.
- Risks/study notes: file handles opened for non-stdin/stdout paths are not explicitly closed; only the two listed proto roots are supplied, so other message types require imports to resolve transitively from those files.

## `sources/perfetto/tools/protos_from_genfs_contexts.sh`
- Purpose: maps SELinux `genfs_contexts` tracing event paths to candidate ftrace proto files.
- Important symbols: shell pipeline filters `u:object_r:debugfs_tracing:s0`, extracts basenames, checks `protos/perfetto/trace/ftrace/$f.proto`, otherwise searches test-data `events/.../format` paths to derive event names.
- Dependencies/integration: tied to checked-in ftrace test data and proto naming conventions.
- Risks/study notes: heavy use of unquoted command substitutions makes whitespace-sensitive behavior fragile; logic is heuristic and can emit `# MISSING` markers rather than failing.

## `sources/perfetto/tools/pull_ftrace_format_files.py`
- Purpose: pulls tracing `format`, `available_events`, and header files from an attached Android device into `src/traced/probes/ftrace/test/data/...`.
- Important symbols/config: `ADB_PATH` is repo-local, not PATH-based; `ensure_single_device()` enforces one chosen device; `get_output_directory()` names snapshots from `ro.build.id`, `ro.build.product`, and kernel release.
- Dependencies/integration: uses `adb shell find ... | while read ... cat` to batch device-side reads efficiently, then reconstructs the file tree locally for test fixtures.
- Risks/study notes: assumes tracefs lives at `/sys/kernel/tracing`; parsing relies on `path: /sys/kernel/tracing/` sentinels not appearing in file bodies; output directory must not already contain files.

## `sources/perfetto/tools/release/extract_changelog_section.py`
- Purpose: extracts one `vX.Y - YYYY-MM-DD:` section body from `CHANGELOG`, for GitHub release-draft automation.
- Important symbols: `extract()` scans with `target_re` for the requested header and `header_re` for the next section boundary, then trims blank lines.
- Dependencies/integration: default changelog path is repo-root `CHANGELOG`; intended for the stable-tag GitHub Actions workflow.
- Risks/study notes: header format is strict, so any changelog style drift breaks extraction; raises `RuntimeError` when the version is absent rather than returning empty output.

## `sources/perfetto/tools/release/gen_release_notes.py`
- Purpose: semi-automates release comms by collecting commits since a tag and generating AI prompts for changelog updates and release notes.
- Important symbols/config: `get_git_commits_since_tag()` auto-detects latest `v*.*` tag via `git tag --sort=-version:refname`; `detect_current_version()` prefers exact-match tag on `HEAD`; prompt generators embed detailed instructions and GitHub URLs.
- Dependencies/integration: assumes a git checkout, interactive user, writable output dir, and an external AI/editor workflow to update `CHANGELOG`.
- Risks/study notes: not a full release generator, only a prompt scaffolder; exits if no commits exist since tag; prompt text bakes style guidance that may drift from actual project conventions.

## `sources/perfetto/tools/release/release_perfetto.py`
- Purpose: interactive release runbook for Perfetto SDK releases: branch setup, tag creation, GitHub artifact packaging, and prebuilts roll.
- Important symbols/config: version parsing via `v(\d+)\.(\d+)`; `create_major_release` vs `create_minor_release`; helpers `run_cmd`, `run_cmd_output`, `confirm`, `prompt`; release branch naming is `releases/v<major>.x`.
- Dependencies/integration: shells out to git, `tools/ninja`, built `perfetto --version`, `tools/release/package-github-release-artifacts`, and `tools/release/roll-prebuilts`; many steps remain manual confirmations.
- Risks/study notes: highly stateful and branch-mutating; no rollback; assumes repository-specific infra and exact artifact count “12”; remote tag/branch existence only warns, so reruns can proceed in partially completed states.

## `sources/perfetto/tools/release/release_python.py`
- Purpose: two-stage automation for releasing the Python package: bump version in `python/setup.py`, then publish from a landed commit and update `download_url`.
- Important symbols/config: `SETUP_PY_PATH`, platform-specific `VENV_PYTHON`, `check_git_clean()`, `bump_version()`, `publish(commit)`, regex extraction/rewrite of `version=` and `download_url=`.
- Dependencies/integration: requires repo-root execution, existing `.venv`, `build` and `twine`, clean git tree, and a manual PR/landing flow between stages.
- Risks/study notes: edits `setup.py` in-place while temporarily checked out to a commit; assumes formatting matches the regexes; build artifacts are cleaned, but failures after PyPI upload still require careful manual follow-through.

## `sources/perfetto/tools/repackage_llvm_demangler.sh`
- Purpose: creates a reproducible tarball containing only LLVM demangler sources/headers from a chosen `llvm-project` gitiles ref.
- Important symbols/config: downloads `llvm/lib/Demangle` and `llvm/include/llvm/Demangle` archives separately, repacks with fixed `--sort`, owner/group, and `--mtime='UTC 2019-01-01'`, then prints `sha256`.
- Dependencies/integration: maintainer-only helper for updating vendored demangler artifacts referenced by dependency-install tooling.
- Risks/study notes: network-dependent and trust-on-ref; leaves temporary directory behind unless the OS cleans it; no validation beyond tar extraction and hashing.

## `sources/perfetto/tools/run-buildtools-binary.sh`
- Purpose: sourced shell helper that `exec`s a platform-specific binary from `buildtools/<os>/$CMD`.
- Important symbols/config: must be sourced, not executed; derives `PROJECT_ROOT`; maps `uname` to `mac`, `linux64`, or `freebsd64`; expects caller to set `CMD`.
- Dependencies/integration: wrapper for shell tooling that wants repo-pinned prebuilts rather than system binaries.
- Risks/study notes: interface is implicit (`CMD` environment variable, shell sourcing); missing quoting around `${BASH_SOURCE[0]%/*}` is acceptable here but stylistically brittle.

## `sources/perfetto/tools/run_buildtools_binary.py`
- Purpose: cross-platform Python wrapper to run repo-pinned build tools like `gn` and `ninja`.
- Important symbols/config: platform mapping to `win/mac/freebsd64/linux64`; prefers `third_party/<cmd>/<cmd>` before `buildtools/<os>/<cmd>`; FreeBSD can fall back to `PATH`.
- Dependencies/integration: used by higher-level scripts such as `gn_utils._tool_path()` to decouple callers from per-OS binary paths.
- Risks/study notes: if neither path exists on non-FreeBSD, `os.execl`/`subprocess.call` will fail late; on Windows it exits from inside `run_buildtools_binary`, unlike POSIX path replacement.

## `sources/perfetto/tools/serialize_test_trace.py`
- Purpose: serializes human-authored test traces (`.py` or `.textproto`) into binary trace bytes on stdout.
- Important symbols/config: mutually exclusive `--out` vs `--descriptor`; default extension descriptors are derived from generated files under `out/.../gen/protos/...`; dispatches to `serialize_python_trace` or `serialize_textproto_trace`.
- Dependencies/integration: depends on generator helpers from `python.generators.diff_tests.utils` and on generated descriptor artifacts from a prior build.
- Risks/study notes: argument contract is strict and enforced with a runtime exception; descriptor-path defaults are convention-heavy; unsupported input extensions hard-fail.

## `sources/perfetto/tools/setup_all_configs.py`
- Purpose: mass-generates GN output directories for many host/cross build configurations and optionally builds one target in each.
- Important symbols/config: build matrices in `MAC_BUILD_CONFIGS`, `ANDROID_BUILD_CONFIGS`, `LINUX_BUILD_CONFIGS`, `ANDROID_ARCHS`, `LINUX_ARCHS`; `--ccache`, `--host-only`, `--android`, `--export-compile-commands`, `--build`.
- Dependencies/integration: invokes repo `tools/gn` and `tools/ninja`; uses `compat.quote` for logging; populates `out/<config>`.
- Risks/study notes: skips clang-based cross Linux configs when generating extra arch variants; assumes only Linux and Darwin hosts; can create many out dirs and long-running builds quickly.

## `sources/perfetto/tools/setup_minikube_cluster.sh`
- Purpose: brings up a local Minikube-based Bigtrace deployment by building Docker images and applying Kubernetes manifests.
- Important symbols/config: operates from `infra/bigtrace/docker`; toggles Docker environment with `eval $(minikube docker-env)` and undo form `-u`; applies worker/orchestrator deployment and service YAMLs.
- Dependencies/integration: requires `minikube`, Docker, and the Bigtrace Docker context under `infra/bigtrace/docker`.
- Risks/study notes: no parameterization, health checks, or idempotence guards beyond whatever Kubernetes provides; `eval`-based environment mutation is shell-session sensitive.

## `sources/perfetto/tools/sync_android_to_github.py`
- Purpose: interactive automation for porting non-public mainline commits to GitHub as stacked cherry-pick PRs, tracking progress via git notes.
- Important symbols/config: remotes `origin` and `goog`; branch prefix `dev/`; git notes ref `refs/notes/commits`; `run_command()` centralizes dry-run, env injection, and error reporting; `main_loop()` performs commit selection, branch creation, cherry-pick, push, PR creation, and note update.
- Dependencies/integration: requires `git`, `gh`, authenticated GitHub CLI, both remotes configured, and git notes fetch/push support; PR bases chain off the previous created GitHub branch.
- Risks/study notes: this is highly operational and stateful; interactive conflict recovery can leave partial branches/notes; filtering skips commits already having a note, not commits already present by other means; script forcibly returns to original branch in `finally`, which helps but does not undo created branches/PRs.

## `sources/perfetto/tools/test_gen_amalgamated.py`
- Purpose: regression test for the amalgamated SDK generator, verifying dependency consistency, output generation, and standalone C++ compilation.
- Important symbols/config: `GN_ARGS` enables generator/embedder mode; `check_amalgamated_dependencies()` compares dumped dependency sets across Android/Linux/mac; `check_amalgamated_build()` compiles `perfetto.cc` plus `test/client_api_example.cc`.
- Dependencies/integration: calls `tools/gen_amalgamated`, platform compiler (`clang++` or LLVM path from `linux_find_llvm.py`), and removes `out/amalgamated` afterward.
- Risks/study notes: dependency comparison is exact-string based, so OS-specific intentional differences would fail; uses `assert False` for subprocess errors rather than richer diagnostics.

## `sources/perfetto/tools/touch_file.py`
- Purpose: creates or updates an empty file, mainly so GN can model no-op metadata-propagation actions with a real output.
- Important symbols: `touch(fname, times=None)` opens in append mode then calls `os.utime`.
- Dependencies/integration: tiny helper for build graph plumbing.
- Risks/study notes: no validation that `--output` is provided; no parent-directory creation.

## `sources/perfetto/tools/write_version_header.py`
- Purpose: emits generated version artifacts for C++ and TypeScript from `CHANGELOG` plus git revision state.
- Important symbols/config: `get_latest_release()` scans the first matching `vN.M` line; `get_git_sha1()` supports env override `PERFETTO_VERSION_HEADER_OVERRIDE_SCM_REVISION`; outputs `PERFETTO_VERSION_STRING()` / `PERFETTO_VERSION_SCM_REVISION()` macros or TS constants.
- Dependencies/integration: used by GN/Soong/Bazel genrules and by the UI build (`build.mjs`) to derive versioned output directories.
- Risks/study notes: changelog parsing is positional and format-sensitive; bazel note explicitly says `PROJECT_ROOT` is inaccurate there, so callers likely rely on `--changelog`/working directory; `write_if_unchanged()` avoids needless rebuild churn.

## `sources/perfetto/ui/.eslintrc.js`
- Purpose: legacy ESLint config for the UI TypeScript codebase, extending Google style and selectively disabling/replacing rules.
- Important configuration: TS parser with `project: './tsconfig.json'`; disables many formatting rules in favor of Prettier; replaces `no-unused-vars`/`no-array-constructor` with TS-aware versions; bans `any`; configures `strict-boolean-expressions` permissively for nullable/string/number cases.
- Dependencies/integration: relies on `@typescript-eslint/*` and `eslint-config-google`; likely transitional now that `eslint.config.js` exists.
- Risks/study notes: coexistence with flat config can confuse tooling depending on ESLint version/invocation path; comments document known rule workarounds rather than strict style purity.

## `sources/perfetto/ui/.prettierrc.yml`
- Purpose: Prettier formatting policy for UI sources.
- Important configuration: trailing commas on, 2-space tabs, semicolons, single quotes, `bracketSpacing: false`, `bracketSameLine: true`, `quoteProps: "consistent"`, prose wrap enabled; SCSS overrides switch to double quotes.
- Dependencies/integration: complements ESLint by owning formatting decisions.
- Risks/study notes: style settings intentionally diverge from many defaults; `proseWrap: "always"` can affect Markdown/text formatting if applied broadly.

## `sources/perfetto/ui/BUILD.gn`
- Purpose: GN entrypoint for building the web UI and its wasm dependencies from the main build graph.
- Important symbols/config: asserts `enable_perfetto_ui`; `group("ui")` depends on `ui_build` plus wasm targets (`proto_utils`, `trace_processor`, memory64 variant, `traceconv`); `nodejs_bin` points at repo `tools/node`.
- Integration role: bridges GN/Ninja world to Node-based UI build by invoking `build.mjs` through `build_tool_wrapper.py`; `deprecation_warning` prints a banner before the actual build action.
- Risks/study notes: outputs are dummy “always execute” stamps, so GN cannot reason about fine-grained UI artifacts; relies on side effects in `build.mjs` writing into `.`.

## `sources/perfetto/ui/build.mjs`
- Purpose: central custom UI build/dev orchestration layer handling wasm builds, asset copying, proto generation, TS type-checking, Vite bundling, service worker manifests, optional HTTP serving, and test execution.
- Important symbols/config: global `cfg` stores output layout and feature flags; `RULES` maps file changes to rebuild actions; `main()` parses many CLI/env options including serve/watch/test/wasm/debug/bigtrace/engine bench/open-trace; `prepareBuildLock()` prevents concurrent writers to one out dir.
- Dependencies/integration: coordinates Python (`write_version_header.py`), repo `tools/gn`/`tools/ninja`, `pbjs`/`pbts`, `tsc`, `vite`, `vitest`, Emscripten, repo assets, generated wasm modules, and a repo-local symlink structure under `ui/out` and `ui/src/gen`.
- Build graph role: replaces conventional separate build tools with a hand-rolled pipeline optimized for very fast incremental rebuilds; in watch+serve mode Vite dev server handles the frontend while worker/service-worker/wasm artifacts still come from filesystem outputs.
- Risks/study notes: very stateful and side-effect heavy; many conventions are path-encoded; task deduping is by JSON-serialized identity; watch mode spans child processes, fs watchers, HTTP middleware, and symlink maintenance; there is little abstraction boundary, so changes here can easily perturb build correctness, versioned asset paths, or dev/prod parity.

## `sources/perfetto/ui/config/syntaqlite_mock.js`
- Purpose: CommonJS Jest stub for `syntaqlite`, whose real package is ESM-only.
- Important symbols: exports a minimal `Engine` class via `module.exports = {Engine}`.
- Dependencies/integration: allows unit tests to import modules that depend on `syntaqlite` without loading the real formatter/runtime.
- Risks/study notes: deliberately incomplete; any test that needs real `syntaqlite` behavior will silently get a dummy type instead.

## `sources/perfetto/ui/eslint.config.js`
- Purpose: current flat-config ESLint setup for the UI, adapting Google config and jsdoc plugin to ESLint 9-era configuration.
- Important configuration: uses `FlatCompat`; manually removes broken deprecated `valid-jsdoc`/`require-jsdoc` from Google config; seeds ignore patterns from `.prettierignore`; applies TS rules to `src/**/*.ts`, including `no-explicit-any`, `consistent-type-imports`, and `no-import-type-side-effects`.
- Dependencies/integration: modern replacement for `.eslintrc.js`; depends on `@eslint/js`, `globals`, `eslint-plugin-jsdoc`, and TypeScript ESLint parser/plugin.
- Risks/study notes: comment notes upstream packaging lag in `eslint-config-google`; only `src/**/*.ts` gets the TS-specific block, so non-`src` TS files are treated differently unless covered elsewhere.

## `sources/perfetto/ui/package.json`
- Purpose: npm manifest for the Perfetto Web UI build, test, lint, and runtime dependencies.
- Important configuration: scripts are `build: node build.mjs`, `test: node build.mjs --run-unittests`, `lint: npx eslint . --ext .js,.ts`; runtime stack includes Mithril, protobufjs, Vite, CodeMirror, syntaqlite, zod, echarts; dev stack includes Playwright, Vitest, TypeScript, ESLint, Prettier, Rollup plugins.
- Dependencies/integration: matches the custom build script’s expectations for CLI binaries in `ui/node_modules/.bin` (`pbjs`, `pbts`, `tsc`, `vite`, `vitest`).
- Risks/study notes: `main` is largely irrelevant for a web app; both Rollup-era and Vite-era packages coexist, reflecting transition rather than a minimal dependency surface.

## `sources/perfetto/ui/playwright.config.ts`
- Purpose: Playwright configuration for UI screenshot/end-to-end testing against the local dev server.
- Important configuration: `testDir: './src'`, snapshots under `../test/data/ui-screenshots`, HTML report under `${OUT_DIR}/ui-test-artifacts`, Chromium-only project with rendering-stability flags, `webServer.command` running `./run-dev-server --no-build --no-depscheck`.
- Dependencies/integration: assumes a prepared `out/ui`-style build tree and dev server on `127.0.0.1:10000`; rebaseline mode is detected via `--update-snapshots`.
- Risks/study notes: snapshot tolerances differ for CI vs rebaseline; `reuseExistingServer: true` can mask stale-server issues; correctness depends on rendering determinism from the custom Chromium launch args.
