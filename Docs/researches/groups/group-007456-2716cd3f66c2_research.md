## `sources/mold/third-party/zstd/zlibWrapper/examples/zwrapbench.c`
- Purpose: standalone benchmark CLI comparing native zstd, zstd streaming, native zlib, and the zlib wrapper in both fresh-context and context-reuse modes.
- Key symbols/deps: `BMK_benchMem`, `BMK_benchCLevel`, `BMK_loadFiles`, `BMK_benchFiles`, `main`; depends on zstd (`ZSTD_*`), zlib-wrapper entrypoints (`ZWRAP_*`), file helpers from `util.h`, timing helpers from `timefn.h`, synthetic data via `RDG_genBuffer`, and integrity checks via `XXH64`.
- Integration/risk/study: exercises ABI compatibility claims of `zstd_zlibwrapper.h` under realistic `deflate`/`inflate` usage, including dictionary and reset flows; global toggles (`ZWRAP_useZSTDcompression`, `ZWRAP_setDecompressionType`) are process-wide and non-thread-safe, and throughput logic assumes one-thread CLI execution.

## `sources/mold/third-party/zstd/zlibWrapper/gzclose.c`
- Purpose: tiny dispatch layer for `gzclose`, split so linkers only pull close support when needed.
- Key symbols/deps: `gzclose(gzFile)` uses `gz_statep` from `gzguts.h` and chooses `gzclose_r` vs `gzclose_w` based on `state.state->mode`; `NO_GZCOMPRESS` removes write-path support.
- Integration/risk/study: relies on the wrapper-specific `gz_statep` union aliasing model; correctness depends on mode values matching `GZ_READ`/write constants defined in `gzguts.h`.

## `sources/mold/third-party/zstd/zlibWrapper/gzcompatibility.h`
- Purpose: compatibility shim for older zlib releases, backfilling missing declarations and lightweight structs.
- Key symbols/deps: version gates on `ZLIB_VERNUM`; declares older `gz*` APIs, defines `z_off64_t` portability aliases, reintroduces `struct gzFile_s`, and prototypes `gzfread`/`gzfwrite`.
- Integration/risk/study: this file is what lets wrapper sources compile across multiple zlib baselines; the main study point is how much the wrapper depends on zlib internal ABI stability for historical versions.

## `sources/mold/third-party/zstd/zlibWrapper/gzguts.h`
- Purpose: private internal header for gz* implementation, minimally patched for zstd wrapper use.
- Key symbols/deps: includes `zstd_zlibwrapper.h` instead of plain `zlib.h`; defines `gz_state`, `gz_statep` union, mode/state constants (`GZ_READ`, `LOOK`, `COPY`, `GZIP`), buffer sizing, error helpers, and platform portability macros.
- Integration/risk/study: central ABI contract for `gzlib.c`/`gzread.c`/`gzwrite.c`; the union-based `gz_statep` is the notable wrapper change to avoid strict-aliasing issues, so any future upstream sync must preserve that adaptation.

## `sources/mold/third-party/zstd/zlibWrapper/gzlib.c`
- Purpose: shared gz file lifecycle/state management for open/seek/error/reporting operations.
- Key symbols/deps: `gz_open`, `gz_reset`, `gzbuffer`, `gzrewind`, `gzseek64`, `gzoffset64`, `gzerror`, `gzclearerr`, `gz_error`; uses low-level file APIs and `inflate`/`deflate` state embedded in `gz_state`.
- Integration/risk/study: this is the common substrate used by both read and write halves; mode parsing includes wrapper-relevant transparent mode and strategy flags, while error-message allocation and LFS/platform branches are the main portability hot spots.

## `sources/mold/third-party/zstd/zlibWrapper/gzread.c`
- Purpose: gz read path with auto-detection of gzip vs raw copy, patched to also recognize zstd frames through the wrapper-backed `inflate`.
- Key symbols/deps: `gz_load`, `gz_avail`, `gz_look`, `gz_decomp`, `gz_fetch`, `gz_skip`, `gz_read`, plus public `gzread`, `gzfread`, `gzgetc`, `gzungetc`, `gzgets`, `gzdirect`, `gzclose_r`.
- Integration/risk/study: `gz_look` explicitly treats `0x28 0xB5` as a zstd header alongside gzip magic, so higher layers can keep using gz APIs while decompression backend switches underneath; buffer choreography around `gzungetc`, partial headers, and EOF/error transitions is where behavior regressions are most likely.

## `sources/mold/third-party/zstd/zlibWrapper/gzwrite.c`
- Purpose: gz write path built on `deflate`, which the wrapper can redirect to zstd compression.
- Key symbols/deps: `gz_init`, `gz_comp`, `gz_zero`, `gz_write`, and public `gzwrite`, `gzfwrite`, `gzputc`, `gzputs`, `gzprintf`, `gzflush`, `gzsetparams`, `gzclose_w`.
- Integration/risk/study: output semantics still present a gzip/zlib-like API while actual compression may be zstd if wrapper toggles are enabled; portability branches contain some stale-looking legacy code paths (`state.state->error`, `size`) that are likely dead in modern builds but worth scrutinizing before broader platform enablement.

## `sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.c`
- Purpose: core compatibility layer that intercepts zlib APIs and optionally reroutes them to zstd compression/decompression while preserving the zlib surface.
- Key symbols/deps: global toggles `g_ZWRAP_useZSTDcompression` and `g_ZWRAPdecompressionType`; context types `ZWRAP_CCtx`/`ZWRAP_DCtx`; exported wrappers for `deflate*`, `inflate*`, `compress*`, `uncompress`, checksum passthroughs, and helper resets like `ZWRAP_deflateReset_keepDict`.
- Integration/risk/study: integration hinges on `Z_PREFIX` symbol remapping and on storing wrapper state inside `z_stream.state`/`reserved`; notable risks are process-global non-thread-safe mode switches, partial zlib feature coverage with explicit “not supported” failures, and subtle header-sniffing logic that swaps between native zlib and zstd mid-stream.

## `sources/mold/third-party/zstd/zlibWrapper/zstd_zlibwrapper.h`
- Purpose: public wrapper header exposing zlib-prefixed APIs plus runtime controls for enabling zstd behavior.
- Key symbols/deps: defines `Z_PREFIX`, includes `<zlib.h>`, exports `zstdVersion`, `ZWRAP_useZSTDcompression`, `ZWRAP_setPledgedSrcSize`, `ZWRAP_deflateReset_keepDict`, `ZWRAP_setDecompressionType`, `ZWRAP_isUsingZSTDdecompression`, `ZWRAP_inflateReset_keepDict`.
- Integration/risk/study: this header is the ABI entrypoint consumers compile against; study the comments carefully because they document important semantic differences, especially process-wide toggles and dictionary/reset expectations.

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/cache_on_google_storage_action.sh`
- Purpose: shared implementation for GitHub composite actions that save/restore tarball caches to GCS.
- Key symbols/deps: `do_restore_cache`, `do_save_cache`, `set_github_output`, `main`; depends on `gcloud storage cp`, `tar`, GitHub Actions env vars, and a regex gate on `INPUT_CACHE_KEY`.
- Integration/risk/study: cache archives are intentionally uncompressed and can exclude paths via `--exclude-from`; restore is conservative (`--keep-old-files`) to avoid overwriting repo-managed files, but cache correctness depends on callers supplying stable keys and valid ignore lists.

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/restore/action.yml`
- Purpose: composite GitHub action wrapper for restore mode of the shared GCS cache script.
- Key symbols/deps: inputs `directory`, `cache_key`, optional `exclude_files`; output `cache_hit`; runs `cache_on_google_storage_action.sh` with `INPUT_ACTION=restore`.
- Integration/risk/study: thin adapter only; behavior and failure modes mostly live in the shell script.

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/save/action.yml`
- Purpose: composite GitHub action wrapper for save mode of the shared GCS cache script.
- Key symbols/deps: inputs `directory`, `cache_key`, optional `exclude_files`; invokes the same shell script with `INPUT_ACTION=save`.
- Integration/risk/study: overwrites existing entries for the same key, so workflow-side key design determines cache isolation and churn.

## `sources/perfetto/.github/actions/install-build-deps/action.yml`
- Purpose: reusable workflow fragment that restores `buildtools/`, runs `tools/install-build-deps`, and conditionally writes refreshed cache state.
- Key symbols/deps: computes `buildtools-$flags` cache key, builds an ignore list from `git ls-tree HEAD:buildtools`, compares `hashFiles('buildtools/**', 'tools/install-build-deps')` against `buildtools_hash_revision_for_cache_on_ci.txt`, then uses the cache save/restore actions.
- Integration/risk/study: this is the key build bootstrap path for Perfetto CI; it avoids caching git-tracked `buildtools/` files, and only updates cache on `main`, reducing churn but making cache freshness depend on the hash-file protocol.

## `sources/perfetto/.github/actions/setup-ccache/action.yml`
- Purpose: standardizes ccache setup for jobs that compile.
- Key symbols/deps: runs `.github/workflows/ccache_env.sh`, appends env to `GITHUB_ENV`, zeros stats, prints config.
- Integration/risk/study: depends on `PERFETTO_CACHE_DIR` already being defined; simple but central because all compile workflows inherit compiler-cache behavior from it.

## `sources/perfetto/.github/workflows/analyze.yml`
- Purpose: top-level CI router deciding which downstream reusable workflows should run for a given push/PR.
- Key symbols/deps: `analyze` job computes `TRIVIAL_CHANGE`, `UI_ONLY_CHANGE`, `BIGTRACE_CHANGE` via `git diff`; child jobs `linux`, `android`, `ui`, `bazel`, `fuzzer`, `bigtrace`, `repo-checks`, `rust-sdk` use those outputs; `ensure-ci-is-green` normalizes final status.
- Integration/risk/study: this file encodes major CI fanout policy; skipping logic is regex-based and easy to accidentally stale, while the final job’s cancellation loop intentionally blocks until the run is cancelled.

## `sources/perfetto/.github/workflows/android-tests.yml`
- Purpose: reusable Android CI workflow building Perfetto for Android, running emulator-backed tests, and persisting shared cache.
- Key symbols/deps: sets `PERFETTO_TEST_GN_ARGS` for `target_os="android"`/`target_cpu="arm"` and `ccache`; uses build deps action, GCS cache action, `tools/run_android_emulator`, `tools/gn`, `tools/ninja`, `tools/run_android_test`.
- Integration/risk/study: coupled to self-hosted runners with Android/emulator support; emulator lifecycle is manual and force-killed, so failures before PID creation or emulator instability are likely operational risks.

## `sources/perfetto/.github/workflows/bazel-tests.yml`
- Purpose: reusable Bazel CI workflow that builds main targets and runs a smoke test using produced binaries.
- Key symbols/deps: configures Bazel disk cache under `/tmp/cache`, enables cache GC flags, builds `//:all` and `//python:all`, then runs `traced`, `traced_probes`, `perfetto`, and `trace_processor_shell`.
- Integration/risk/study: validates the Bazel build path independently from GN/Ninja; cache GC policy and long-lived background processes are the main operational points to watch.

## `sources/perfetto/.github/workflows/bigtrace-tests.yml`
- Purpose: conditional Bigtrace UI build workflow that publishes artifacts and comments PRs with a build URL.
- Key symbols/deps: builds `ui/build --bigtrace`, uploads `out/ui/ui/dist` to GCS, exports `BIGTRACE_BUILD_URL`, then uses `actions/github-script` to append/update a marker comment.
- Integration/risk/study: only triggered when `analyze.yml` detects `ui/src/bigtrace/` changes; comment accumulation is append-only, so PR comments can grow over time.

## `sources/perfetto/.github/workflows/ccache_env.sh`
- Purpose: emits ccache environment configuration derived from the repo and dependency installer state.
- Key symbols/deps: requires `PERFETTO_CACHE_DIR`; computes `DEPS_SHA` from `tools/install-build-deps`; sets `CCACHE_BASEDIR`, `CCACHE_DIR`, `CCACHE_MAXSIZE`, sloppiness, compression, compiler check, umask, and dependency mode.
- Integration/risk/study: ties cache invalidation to installer-script content rather than compiler binary mtimes, which is a deliberate reproducibility/perf tradeoff.

## `sources/perfetto/.github/workflows/chromium-copybara-import.yml`
- Purpose: PR workflow that ensures Copybara import PR bodies include `GitOrigin-RevId` so merge commits preserve chromium provenance.
- Key symbols/deps: gated to `github.head_ref == 'dev/copybara/chromium_tmp'`; uses `actions/github-script` to scan PR commits, patch PR body, and verify the resulting merge message contains the rev ID.
- Integration/risk/study: tightly scoped automation for a single import branch; failures are correctness-preserving because they stop the PR rather than silently dropping origin metadata.

## `sources/perfetto/.github/workflows/cut-canary.yml`
- Purpose: manual release-management workflow opening a PR that updates `canary` to match `main`’s tree while preserving branch history.
- Key symbols/deps: mints GitHub App token, checks out `canary`, fetches `main`, uses `git merge -s ours` plus `git read-tree`, reuses branch `dev/github-bot/cut-canary`, and opens a PR via `gh`.
- Integration/risk/study: implements a tree-replacing merge policy described in comments; correctness depends on maintainers merging with a merge commit, not squash/rebase.

## `sources/perfetto/.github/workflows/finalize-release.yml`
- Purpose: manual post-LUCI workflow attaching release artifacts to an existing draft GitHub release.
- Key symbols/deps: validates `version` input against `^v[0-9]+\.[0-9]+$`, checks out the tag, verifies draft release existence with `gh`, installs gcloud, runs `tools/release/package-github-release-artifacts`, uploads staged zips.
- Integration/risk/study: this is the GitHub-side finish step after external build infrastructure; idempotency is explicit via `gh release upload --clobber`.

## `sources/perfetto/.github/workflows/fuzzer-tests.yml`
- Purpose: reusable CI workflow ensuring fuzzers build and can execute one iteration.
- Key symbols/deps: GN args enable `is_fuzzer=true is_asan=true`; builds `fuzzers`; then finds `*_fuzzer` executables and runs each with `-runs=1`.
- Integration/risk/study: this is build/smoke coverage only, with real fuzzing delegated to OSS-Fuzz; visible risk is reliance on `${OUT_PATH}` in the loop without showing where it is set in this file.

## `sources/perfetto/.github/workflows/linux-tests.yml`
- Purpose: main reusable Linux CI matrix covering debug/release and sanitizer/compiler variants.
- Key symbols/deps: matrix defines GN args and install-build-deps flags; steps run GN/Ninja, unit/integration tests, diff tests, optional Python tests, optional functional benchmarks, artifact upload, and cache save.
- Integration/risk/study: this is the broadest validation workflow and drives most native coverage; study the host/target `trace_processor_shell` selection and config-specific test gating, since they encode hard-won build/runtime portability rules.

## `sources/perfetto/.github/workflows/pr-branch-check.yml`
- Purpose: guardrail preventing PRs from targeting `dev/*` branches, which would accidentally stack merges.
- Key symbols/deps: runs on PRs to `dev/**/*`; single bash step emits an explanatory failure and exits nonzero.
- Integration/risk/study: intentionally simple policy workflow; it complements human stacked-PR practices rather than code/build validation.

## `sources/perfetto/.github/workflows/promote-stable.yml`
- Purpose: manual workflow opening a PR that updates `stable` to the `canary` tree and prepares the next release line.
- Key symbols/deps: extracts `vX.Y` from the top released `CHANGELOG` entry, verifies the tag does not already exist, performs tree-replacing merge, reuses branch `dev/github-bot/promote-stable`, and opens a PR with `gh`.
- Integration/risk/study: release gating is encoded in the changelog format itself, so changelog discipline directly controls whether promotion can proceed.

## `sources/perfetto/.github/workflows/repo-checks.yml`
- Purpose: reusable non-platform-specific validation workflow for presubmit logic, generated artifacts, SDK amalgamation, and docs.
- Key symbols/deps: fetches merge parents, optionally fetches upstream base, installs deps with `--ui`, runs `tools/run_presubmit`, `tools/gen_all --check-only`, `tools/test_gen_amalgamated.py`, and `infra/perfetto.dev/build`.
- Integration/risk/study: this is the repo hygiene layer complementing compile/test workflows; it depends heavily on helper scripts outside the manifest, so follow those scripts next when studying policy or generation rules.

## `sources/perfetto/.github/workflows/require-two-reviewers-for-fork-prs.yml`
- Purpose: policy workflow enforcing two Google-org approvals on fork-origin PRs.
- Key symbols/deps: runs on `pull_request_target`; uses GitHub REST via `curl` and `jq` to inspect latest approvals and public org membership under org `1342004`.
- Integration/risk/study: security-sensitive because it uses `pull_request_target`, but it does not check out PR code; membership check only sees public membership, so private memberships appear as non-members by design.

## `sources/perfetto/.github/workflows/rust-sdk-tests.yml`
- Purpose: reusable CI for the Rust SDK, covering format, generated bindings, build, tests, and clippy.
- Key symbols/deps: sets `RUSTUP_HOME`/`CARGO_HOME`, installs rust deps, optionally checks formatting against upstream, regenerates amalgamated C SDK sources, builds `perfetto-sys` with `bindgen`, diffs generated `bindings.rs`, then builds/tests/clippies `contrib/rust-sdk`.
- Integration/risk/study: notable integration point is the pre-generated bindings verification, which prevents drift between checked-in FFI bindings and generated output.

## `sources/perfetto/.github/workflows/sync-protos.yml`
- Purpose: scheduled/manual automation to regenerate protobuf-derived artifacts and open/update a PR when outputs change.
- Key symbols/deps: uses GitHub App auth, optionally installs `gh`, generates `out/proto_sync`, runs `tools/gen_all --protos`, checks `git status`, closes stale PRs/branch, then uses `peter-evans/create-pull-request`.
- Integration/risk/study: this codifies generated-file freshness as a bot-owned branch/PR flow; it is safe against stale PR buildup by explicitly closing and deleting previous sync branches.

## `sources/perfetto/.github/workflows/tag-on-stable-push.yml`
- Purpose: automatic workflow triggered by pushes to `stable` that creates the release tag and draft GitHub release if missing.
- Key symbols/deps: derives version via `tools/write_version_header.py --stdout --no_git`, skips if tag exists, pushes annotated tag with GitHub App token, extracts release notes from changelog via `tools/release/extract_changelog_section.py`, creates draft release with `gh`.
- Integration/risk/study: this is the bridge from branch promotion to published release metadata; idempotency comes from the explicit tag existence check and “release exists” short-circuit.

## `sources/perfetto/.github/workflows/ui-tests.yml`
- Purpose: reusable UI CI workflow building the web UI, publishing preview artifacts, running unit/integration tests, checking formatting, and uploading test artifacts.
- Key symbols/deps: uses `ui/build`, `ui/run-unittests`, `ui/run-integrationtests`, `ui/format-sources`; uploads both preview build and test artifacts to GCS; comments PRs with a persistent marker comment.
- Integration/risk/study: depends on self-hosted runners with Xvfb/OpenGL; visible TODO/debug step (`glxinfo -B`) suggests ongoing runner graphics diagnostics.

## `sources/perfetto/.github/workflows/update-codeowners.yml`
- Purpose: scheduled/manual automation regenerating `.github/CODEOWNERS` from distributed ownership files and opening a PR when it changes.
- Key symbols/deps: checks out `main`, sets up Python, runs `python3 tools/gen_github_codeowners`, diffs `.github/CODEOWNERS`, uses `peter-evans/create-pull-request`.
- Integration/risk/study: deliberately runs on `main` to avoid executing modified scripts from PR branches, which is a good security pattern for automation workflows.

## `sources/perfetto/.gn`
- Purpose: GN repo root config pointing GN at Perfetto’s standalone build config and Python interpreter.
- Key symbols/deps: `buildconfig = "//gn/standalone/BUILDCONFIG.gn"` and `script_executable = "python3"`.
- Integration/risk/study: tiny but fundamental; all `tools/gn gen ...` invocations in the workflows ultimately anchor through this file.
