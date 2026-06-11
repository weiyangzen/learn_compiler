## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_mac.json`
Purpose: LUCI recipe expectation snapshot for the official mac CI builder. It records the exact nested steps, commands, and annotations the recipe test expects when building and publishing mac artifacts.

Important symbols/configuration: two platform subtrees, `mac-amd64` and `mac-arm64`; mac toolchain install via CIPD package `infra/tools/mac_toolchain/${platform}` pinned to `git_revision:e9b1fe29...`; Xcode install/select/reset steps; GN args include `is_clang=true monolithic_binaries=true is_debug=false enable_perfetto_etm_importer=false target_os="mac"` with `target_cpu` set to `x64` or `arm64`; build targets are `trace_processor_shell`, `traceconv`, `tracebox`, `perfetto`, `traced`, `traced_probes`.

Dependencies: git checkout, `tools/install-build-deps`, `tools/gn`, `tools/ninja`, `macos_sdk` support, `gsutil` uploads, and CIPD package build/register flows.

Integration role: this fixture validates `GenTests(api)` + `RunSteps()` output for the mac official builder, including artifact publication to GCS and CIPD. It is the regression oracle for recipe behavior on mac.

Risks: highly brittle to any step rename, ref/path normalization, toolchain pin update, artifact list change, or nesting change. The snapshot also encodes upload layout and package naming, so even small release-process changes require fixture refresh.

Study notes: unlike Windows, uploads come from `out/<platform>/stripped`; each artifact is uploaded both to a revision directory and `latest`, then registered in CIPD under `perfetto/<artifact>/<platform>`.

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_tag.json`
Purpose: expectation snapshot for an official tagged Linux release build. It captures release-specific publishing behavior that differs from ordinary branch builds.

Important symbols/configuration: fetches `refs/tags/upstream/v50.1`; builds `linux-amd64`, `linux-arm`, and `linux-arm64`; `build-deps` adds `--linux-arm`; GCS uploads go to three prefixes per artifact: `v50.1/...`, `latest/...`, and `latest-tagged/...`; CIPD registration adds both refs `latest` and `latest-tagged` and tags `git_revision:` plus `git_tag:v50.1`; SDK upload stage generates and zips both C and C++ amalgamated SDKs.

Dependencies: same recipe toolchain as Linux branch builds plus `archive` for zipping SDK outputs and `tools/gen_amalgamated` for SDK generation.

Integration role: tests the tagged-release branch of `RunSteps()`, especially propagation of `maybe_git_tag` into GCS paths, CIPD refs/tags, and SDK uploads.

Risks: release semantics are encoded in many repeated expected commands; adding/removing artifacts or changing tag naming ripples through hundreds of lines. The SDK stage is also tied to exact filenames `perfetto.h/.cc` and `perfetto_c.h/.cc`.

Study notes: this file is the clearest map of release publication policy: binaries for three Linux targets, plus tagged SDK archives, all mirrored into versioned and rolling locations.

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_win.json`
Purpose: expectation snapshot for the official Windows CI builder, covering checkout, Windows SDK setup, build, and artifact publication.

Important symbols/configuration: uses Windows path separators throughout; `build-deps` passes `--no-dev-tools`; Windows SDK is installed from CIPD package `chrome_internal/third_party/sdk/windows` at `uploaded:2024-01-11`; environment is populated from `SetEnv.x64.json` and injected into GN/Ninja via `VSINSTALLDIR` and `PATH`; GN args omit explicit `target_os/target_cpu`; build targets are only `trace_processor_shell`, `traceconv`, `perfetto`, `traced`.

Dependencies: git, `tools/install-build-deps`, `windows_sdk`, `tools/gn`, `tools/ninja`, `gsutil`, `cipd.bat`.

Integration role: validates the Windows-specific branch in `RunSteps()` and `BuildForPlatform()`, including lack of stripped binaries and `.pdb` sidecar uploads.

Risks: depends on exact Windows SDK package/version and JSON environment layout. Artifact expectations are platform-filtered; if `tracebox` or `traced_probes` ever become supported on Windows, both recipe logic and fixture must change.

Study notes: Windows publication differs materially from Unix targets: binaries come straight from `out/windows-amd64`, each uploaded artifact also gets `.pdb` uploads, and CIPD packages contain `.exe` files only.

## `sources/perfetto/infra/luci/recipes/perfetto.expected/unofficial.json`
Purpose: expectation snapshot for a non-official Linux build. It verifies that unofficial builders compile all Linux targets but do not publish artifacts.

Important symbols/configuration: branch fetch from `refs/heads/main`; `build-deps --linux-arm`; platform groups for `linux-amd64`, `linux-arm`, `linux-arm64`; each group runs `gn gen`, `gn clean`, `ninja` with the six main targets.

Dependencies: git, `tools/install-build-deps`, `tools/gn`, and `tools/ninja`. No `gsutil`, `cipd`, or SDK steps appear.

Integration role: exercises the early return in `BuildForPlatform()` when builder name does not include `official`, and skips the Linux `SDK upload` stage for non-official builders.

Risks: easy to accidentally regress by widening upload conditions or changing builder-name matching. The fixture is also sensitive to target-list changes across all Linux platforms.

Study notes: this file is useful to isolate “build-only” behavior from release/publishing behavior in `perfetto.py`.

## `sources/perfetto/infra/luci/recipes/perfetto.py`
Purpose: LUCI recipe that checks out Perfetto, installs build dependencies, builds per-platform artifacts, optionally uploads binaries/CIPD packages, and publishes SDK zip archives for official Linux/tagged builds.

Important symbols/configuration: `DEPS` pulls recipe modules for gsutil, archive, buildbucket, cipd, context, file/path/platform/step, and platform SDK helpers; `PROPERTIES['repository']` defaults to the Chromium mirror of the GitHub repo; `ARTIFACTS` defines published targets plus platform filters and one filename override for `heapprofd_glibc_preload`; `BuildContext` carries `src_dir`, `git_revision`, and optional tag; `GnArgs()` centralizes GN flags and cross-target mapping; `should_build_artifact()` gates per-platform artifact selection.

Dependencies: `tools/install-build-deps`, `tools/gn`, `tools/ninja`, `tools/gen_amalgamated`, GCS bucket `perfetto-luci-artifacts`, CIPD packaging/register APIs, Buildbucket input ref selection, and SDK wrappers `api.macos_sdk()` / `api.windows_sdk()`.

Integration role: this is the source-of-truth orchestrator for the expectation JSON files. `RunSteps()` decides checkout ref, dependency-install mode, platform matrix, and whether official/tagged publication paths run. `GenTests()` synthesizes test cases that emit the `.expected/*.json` snapshots.

Risks: official/unofficial behavior is keyed off substring matching on `api.buildbucket.builder_name`; that is convenient but fragile to builder renames. `GnArgs()` special-cases only `android/linux/mac`, so Windows depends on host-native defaults. Artifact publication logic fans out to GCS, PDB uploads, and CIPD, making changes high blast-radius. The fixture behavior also depends on Buildbucket’s populated ref string.

Study notes: the most important control points are `UploadArtifact()`, `UploadSDK()`, and `RunSteps()`. The `ARTIFACTS` table is effectively the ABI/public-delivery manifest for binaries and should be read first when tracing publication behavior.

## `sources/perfetto/infra/perfetto-get.appspot.com/Makefile`
Purpose: minimal operator Makefile for local testing and deployment of the `perfetto-get.appspot.com` App Engine service.

Important symbols/configuration: `test` runs `dev_appserver.py .`; `deploy` runs `gcloud app deploy app.yaml --project perfetto-get`; `.PHONY` marks both targets.

Dependencies: Google App Engine dev server and `gcloud` CLI.

Integration role: developer entrypoint around the adjacent App Engine config and Flask app.

Risks: no environment validation, no dependency install step, and deployment is hard-coded to project `perfetto-get`.

Study notes: this file shows the service is intended to be deployed independently from the main site app.

## `sources/perfetto/infra/perfetto-get.appspot.com/app.yaml`
Purpose: App Engine deployment manifest for the `perfetto-get` service.

Important symbols/configuration: `runtime: python312`; `basic_scaling` with `max_instances: 2` and `idle_timeout: 60m`; single catch-all handler routes all URLs to `main.app`, forces HTTPS via `secure: always`, and uses HTTP 301 redirects.

Dependencies: App Engine standard environment and the WSGI app object `app` in `main.py`.

Integration role: binds incoming traffic to the Flask handler and establishes scaling/runtime behavior.

Risks: all requests hit one handler; misbehavior in `main.py` affects the whole service. Runtime and legacy support files should stay consistent with the actual deployment environment.

Study notes: the handler config complements `main.py`’s own redirect logic; App Engine enforces HTTPS before the app sees most traffic.

## `sources/perfetto/infra/perfetto-get.appspot.com/appengine_config.py`
Purpose: legacy App Engine vendor-path bootstrap.

Important symbols/configuration: `PATH = 'lib'`; `vendor.add(PATH)` appends vendored libraries for imports.

Dependencies: `google.appengine.ext.vendor`.

Integration role: enables import resolution from a checked-in `lib` directory if present in the deployed app.

Risks: this is tied to older App Engine packaging conventions; compatibility with `python312` is not obvious from this file alone.

Study notes: the file is tiny but signals the service may rely on vendored third-party packages rather than only runtime-installed dependencies.

## `sources/perfetto/infra/perfetto-get.appspot.com/index.yaml`
Purpose: App Engine Datastore index manifest.

Important symbols/configuration: only `indexes:` with `# AUTOGENERATED`, no actual indexes declared.

Dependencies: App Engine datastore tooling, though no datastore usage is visible here.

Integration role: placeholder config required by some App Engine workflows.

Risks: likely stale if the service truly has no datastore usage; if datastore queries are added later, indexes must be regenerated.

Study notes: with only the visible code, this file appears inert.

## `sources/perfetto/infra/perfetto-get.appspot.com/main.py`
Purpose: small Flask service that redirects `/` to the docs site and serves raw tool scripts from the Perfetto GitHub repository with a simple in-memory cache.

Important symbols/configuration: `BASE` points at `https://raw.githubusercontent.com/google/perfetto/main/%s`; `RESOURCES` maps public names to repo paths (`tracebox`, `traceconv`, `trace_processor`); `CACHE_TTL = 3600`; `cache` stores `CacheEntry(contents, expiration)`; `DeleteStaleCacheEntries()` evicts expired entries; `fetch_artifact()` lowercases the requested resource, validates it, fetches/caches response text, and returns it with `Content-Disposition: attachment`.

Dependencies: `Flask`, `requests`, `time`, and network access to GitHub raw content.

Integration role: provides a stable download endpoint decoupled from raw GitHub URLs, likely for bootstrap/install flows.

Risks: global in-memory cache is per-process and unsynchronized; failed or slow upstream fetches directly affect request latency; response headers omit an explicit content type on success and serve text content only; imported `base64` is unused.

Study notes: only three resources are exposed, and the service fetches source text, not binaries. Cache eviction happens opportunistically on request.

## `sources/perfetto/infra/perfetto.dev/BUILD.gn`
Purpose: GN build graph for generating the static `perfetto.dev` site, including markdown docs, API/proto references, SQL reference pages, SCSS assets, and copied frontend dependencies.

Important symbols/configuration: guarded by `assert(enable_perfetto_site)`; `nodejs_bin` points to hermetic `../../tools/node`; `perfetto_website_out_dir = "$root_out_dir/site"`; `site` group aggregates all outputs; reusable templates `nodejs_script`, `md_to_html`, and `proto_reference` define most generation rules; `node_modules` installs dependencies with `pnpm install --shamefully-hoist --frozen-lockfile`; generated docs include TOC, index, SQL stats/tables, stdlib docs, trace proto references, and rendered copies of markdown docs.

Dependencies: GN, Node/pnpm/npm hermetic tool wrappers, Sass, Highlight.js, Mermaid, markdown rendering JS scripts, Python doc generators, proto files, trace-processor headers/tables, and globbing helper `../../gn/standalone/glob.py`.

Integration role: this is the build-time source of the static assets later served by the App Engine frontend in `infra/perfetto.dev/appengine/main.py`.

Risks: multiple comments note generation-time globbing, so adding/removing markdown, table headers, or assets requires rerunning `gn gen`; dependency installation is locked to `pnpm-lock.yaml`; target names derived from filenames can be fragile if path conventions change.

Study notes: read `site`, then `md_to_html`, then the glob-driven sections. The `removed_renamed_moved_files` block is notable because it preserves old docs URLs by generating placeholder pages that rely on client-side redirect logic elsewhere.

## `sources/perfetto/infra/perfetto.dev/appengine/app.yaml`
Purpose: App Engine manifest for the `perfetto.dev` serving app.

Important symbols/configuration: `runtime: python38`; `instance_class: B1`; `basic_scaling` with up to 4 instances and 10-minute idle timeout.

Dependencies: App Engine standard environment and the Flask app in the sibling `main.py`.

Integration role: runtime container for the static-site proxy service that reads from GCS.

Risks: runtime is older than the `perfetto-get` app’s Python 3.12 config, so operational assumptions differ across services.

Study notes: this file is intentionally minimal because most routing is handled in application code.

## `sources/perfetto/infra/perfetto.dev/appengine/main.py`
Purpose: Flask frontend for `perfetto.dev` that serves static site assets from a Google Cloud Storage bucket and performs domain/protocol canonicalization.

Important symbols/configuration: `BUCKET_NAME = 'perfetto.dev'`; global `bucket` cache and `is_local_testing_instance` flag; routes for `/_ah/*` lifecycle ignore, `/docs` redirect, and catch-all `main(path='')`; HTTPS enforcement except during local testing; host canonicalization from `www.perfetto.dev` to apex and `docs.perfetto.dev` to `/docs/`; appends `index.html` for trailing-slash paths; sets cache-control to 1 day for `.png`/`.svg`, 10 minutes otherwise; local mode uses `get_credentials_for_local_testing()` with OAuth console flow and then runs on `127.0.0.1:8082`.

Dependencies: `flask`, `google.cloud.storage`, `google_auth_oauthlib.flow`, GCS bucket contents matching site paths.

Integration role: runtime serving layer for artifacts generated by `infra/perfetto.dev/BUILD.gn`; it does not build content itself, only reads blobs from GCS and maps URLs to object names.

Risks: global bucket client initialization is lazy and process-local; missing blobs become 404s with no fallback; cache policy is extension-based and does not cover other static types explicitly; local auth uses embedded public OAuth client info and interactive console flow.

Study notes: the serving path logic is intentionally simple: URL normalization first, then direct GCS lookup. This file is the production boundary between generated site content and public HTTP behavior.
