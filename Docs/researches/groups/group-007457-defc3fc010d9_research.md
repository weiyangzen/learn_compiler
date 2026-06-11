## `sources/perfetto/BUILD.gn`
- Purpose: top-level GN aggregation file. It decides which Perfetto binaries, libraries, tests, tools, and helper groups become reachable from `all`/`default` based on feature flags and embedder mode.
- Important configuration: nearly every branch is gated by booleans from imported `gn/perfetto.gni` and `gn/test.gni`, including `enable_perfetto_platform_services`, `enable_perfetto_trace_processor`, `enable_perfetto_traceconv`, `perfetto_build_standalone`, `build_with_chromium`, `monolithic_binaries`, and Android/host/cross-compilation checks.
- Dependencies/integration: pulls targets from many subtrees (`src/...`, `protos/...`, `examples/...`, `test/...`, `ui`, `infra/perfetto.dev`). `all_targets` is the central accumulator that feeds the final `group("all")`.
- Integration role: bridges standalone Perfetto, Android-tree style builds, and Chromium embedding. It also defines two different `libperfetto` targets depending on context: Android/platform-services packaging vs Chromium `component("libperfetto")`.
- Risks: comments call out GN target discovery hazards; adding deps from another `BUILD.gn` can unintentionally drag incompatible targets into Chromium defaults. There is also acknowledged duplication/confusion around multiple `libperfetto` targets.
- Study notes: the file is best read as build-policy, not implementation. Follow feature-flag branches to understand what artifacts exist in each build mode, especially host-toolchain `traceconv`, Android CTS/VTS deps, and standalone-only CI/codegen checks.

## `sources/perfetto/MODULE.bazel`
- Purpose: bzlmod entrypoint for Perfetto’s Bazel build. It declares direct module deps, Android SDK/NDK toolchains, Perfetto-specific repository extensions, and Maven artifacts for Android tests.
- Important configuration: module name/version are minimal (`perfetto`, `0.0.0`). Abseil uses both `bazel_dep` and `git_override`, pinning an exact commit; Android SDK is configured for API 35 / build-tools `35.0.1`, NDK for API 26.
- Dependencies: `abseil-cpp`, `re2`, `bazel_skylib`, `platforms`, `protobuf`, `rules_python`, `rules_android`, `rules_jvm_external`, `rules_android_ndk`, plus local extensions `//bazel:perfetto_cfg_ext.bzl` and `//bazel:perfetto_deps.bzl`.
- Integration role: establishes hermetic external inputs for standalone Bazel builds and creates repos consumed later as `@perfetto_cfg`, `@androidsdk`, `@androidndk`, and `@perfetto_maven`.
- Risks: version skew is possible because some deps are mirrored in `bazel/deps.bzl`; comments indicate Android tooling assumes environment variables populated by project scripts. The hardcoded SDK/NDK API levels are important compatibility constraints.
- Study notes: this file is the Bazel analogue of top-level dependency bootstrapping, while actual target macros live in `bazel/rules.bzl`.

## `sources/perfetto/PerfettoIntegrationTests.xml`
- Purpose: Tradefed test config for running native `perfetto_integrationtests` on Android devices.
- Important configuration: tags the suite as `apct` and `apct-native`; uses `PushFilePreparer` with cleanup enabled; pushes the binary to `/data/local/tests/unrestricted/perfetto_integrationtests`.
- Dependencies: depends on Tradefed classes `PushFilePreparer` and `GTest`, and on a built artifact named `perfetto_integrationtests`.
- Integration role: connects Perfetto’s native integration test binary into Android test infrastructure rather than Bazel/GN local execution.
- Risks: the config assumes device filesystem access to `/data/local/tests/unrestricted` and a matching produced binary name. No sharding, args, or environment customization are visible here.
- Study notes: this is thin orchestration only; test behavior comes from the native binary, not from this XML.

## `sources/perfetto/ai/skills/perfetto_infra_getting_trace_processor/BUILD`
- Purpose: Bazel packaging for one AI skill named `perfetto_infra_getting_trace_processor`.
- Important configuration: public package visibility and default license come from `@perfetto_cfg//:perfetto_cfg.bzl`; defines both a validation test and a skill target.
- Dependencies: loads `perfetto_agent_skill` and `perfetto_validate_skill_test` from `@perfetto//bazel:rules.bzl`; packages `SKILL.md`, `references/**`, `assets/**`, and optional `scripts/**`.
- Integration role: exposes skill content as a build target in environments where `agent_skill` is overridden to a real implementation.
- Risks: in standalone Bazel, `perfetto_agent_skill` is a noop by default, so presence of the target may depend on embedder overrides; validation semantics are not visible here.
- Study notes: this BUILD file is purely metadata; the actual skill content is intentionally outside the provided subset.

## `sources/perfetto/ai/skills/perfetto_infra_querying_traces/BUILD`
- Purpose: identical packaging pattern for the `perfetto_infra_querying_traces` AI skill.
- Important configuration: same public visibility and license wiring via `PERFETTO_CONFIG`.
- Dependencies: same macro pair from `@perfetto//bazel:rules.bzl`; collects `SKILL.md`, `references/**`, `assets/**`, `scripts/**`.
- Integration role: registers another skill unit for internal/extended Bazel environments that support skill targets.
- Risks: same noop-by-default behavior in standalone builds; any missing referenced assets/scripts would affect packaging, but file existence is not visible here.
- Study notes: compare with the other skill BUILDs to see a standardized contract for skill bundles.

## `sources/perfetto/ai/skills/perfetto_workflow_android_heap_dump/BUILD`
- Purpose: Bazel packaging for the `perfetto_workflow_android_heap_dump` AI skill.
- Important configuration: same package-wide license/visibility defaults and same validation-test pattern.
- Dependencies: `perfetto_agent_skill`, `perfetto_validate_skill_test`, and globbed content rooted at `SKILL.md`.
- Integration role: integrates AI workflow documentation/assets/scripts into the build graph without exposing implementation details here.
- Risks: same as the other skill BUILDs: effective behavior depends on `PERFETTO_CONFIG.rule_overrides`.
- Study notes: the consistency across all three skill BUILDs suggests `rules.bzl` is the real abstraction point.

## `sources/perfetto/bazel/BUILD`
- Purpose: small Bazel support file exporting a test shell script and defining reusable platform/config selectors.
- Important symbols/configuration: `config_setting`s for macOS, Linux, FreeBSD, Windows, and arm64 CPU; Android `platform(...)` definitions for `arm64-v8a` and `x86_64`.
- Dependencies: relies on `@platforms//...` constraints; exported `run_ait_with_adb.sh` is consumed privately by a custom rule in `run_ait_with_adb.bzl`.
- Integration role: provides low-level selection primitives used by `select()` logic in macros like `default_cc_args()` from `rules.bzl`.
- Risks: `os_windows` explicitly notes it does not imply MSVC, so consumers must not over-assume toolchain semantics.
- Study notes: this file is infrastructure glue; its impact is disproportionate because many macros branch on these config labels.

## `sources/perfetto/bazel/deps.bzl`
- Purpose: WORKSPACE-era dependency bootstrap for embedders not using bzlmod.
- Important configuration: `perfetto_deps()` conditionally registers external repos via `_add_repo_if_not_existing`; comments explicitly require sync with `tools/install-build-deps` and `bazel/perfetto_deps.bzl`.
- Dependencies: pulls protobuf 31.1, hermetic sqlite/sqlite_src archives, linenoise, expat, zlib, LLVM demangle snapshot, bazel_skylib, OpenCSD, RE2, and Abseil.
- Integration role: gives external consumers one function to populate third-party repos expected by Perfetto BUILD files.
- Risks: the TODO is significant: WORKSPACE embedders are described as currently broken because `bazel/rules.bzl` unconditionally loads `@rules_android`. This file does not solve that transitive dependency chain.
- Study notes: compare with `MODULE.bazel` and `perfetto_deps.bzl`; this file includes more bootstrapping for protobuf/abseil/re2 because bzlmod handles those elsewhere.

## `sources/perfetto/bazel/perfetto_cfg_ext.bzl`
- Purpose: bzlmod extension that synthesizes a `@perfetto_cfg` repo exposing `PERFETTO_CONFIG`.
- Important symbols: `_perfetto_cfg_repository_impl`, repository rule `_perfetto_cfg_repository`, module extension `perfetto_cfg_ext`.
- Dependencies: symlinks `@perfetto//bazel/standalone:perfetto_cfg.bzl` into the generated repo and writes a tiny `BUILD.bazel` exporting it.
- Integration role: normalizes config lookup to `@perfetto_cfg//:perfetto_cfg.bzl`, letting Bazel files avoid hardcoding standalone vs embedded config locations.
- Risks: this extension assumes the standalone config file shape is valid for the consuming module. Any future split between standalone and embedded config would need changes here.
- Study notes: the key mechanism is repository synthesis by symlink, not value copying.

## `sources/perfetto/bazel/perfetto_deps.bzl`
- Purpose: bzlmod module extension for Perfetto-specific third-party repositories.
- Important configuration: creates only Perfetto-owned repos (`perfetto_dep_*`) and returns `extension_metadata(reproducible = True, ...)`.
- Dependencies: sqlite/sqlite_src archives, linenoise, expat, zlib, LLVM demangle archive, and OpenCSD.
- Integration role: complements `MODULE.bazel` by handling repos that are not cleanly represented as plain `bazel_dep`s or that need custom `build_file`s.
- Risks: unlike `deps.bzl`, this extension does not register protobuf, abseil, or re2; that split is intentional but easy to overlook during version updates.
- Study notes: the metadata’s `root_module_direct_deps` list is a useful inventory of what the extension contributes.

## `sources/perfetto/bazel/proto_gen.bzl`
- Purpose: defines custom Bazel rules for generating Perfetto protobuf-derived C++ sources and concatenated descriptor sets.
- Important symbols/configuration: `proto_gen` rule with attrs `deps`, `plugin`, `wrapper_namespace`, `suffix`, `protoc`, `root`; `proto_descriptor_gen` concatenates descriptor-set outputs.
- Dependencies: consumes `ProtoInfo` from proto deps, invokes `protoc`, and optionally a custom plugin executable. Uses `ctx.bin_dir`, `ctx.label.workspace_root`, and `root` to support standalone, external-repo, and embedded layouts.
- Integration role: underpinning codegen used by higher-level macros in `rules.bzl` for protozero, IPC, and C++ generator outputs.
- Risks: output path rewriting is subtle. `root`, `workspace_root`, and `strip_base_path` determine both protoc import paths and output file placement; embedder path mismatches are a likely failure mode. `proto_descriptor_gen` simply `cat`s descriptor sets in order, so it assumes concatenation is valid for consumers.
- Study notes: the custom generator intentionally exposes `.cc` as default output and headers via an `OutputGroupInfo`, which explains the later filegroup wrappers in `rules.bzl`.

## `sources/perfetto/bazel/rules.bzl`
- Purpose: central macro layer for Perfetto’s Bazel build. It wraps native rules, injects default C/C++ flags, exposes Android/proto/codegen helpers, and provides override hooks for embedders.
- Important symbols/configuration: `default_cc_args()`, `_rule_override()`, `_merge_dicts()`, specialized macros like `perfetto_cc_protozero_library`, `perfetto_cc_ipc_library`, `perfetto_cc_protocpp_library`, `perfetto_android_jni_library`, `perfetto_cpp_blob_header`, `perfetto_cc_tp_tables`, plus noop AI skill macros.
- Dependencies: relies heavily on `PERFETTO_CONFIG` for root labels, dep targets, default copts/cxxopts, and override dispatch. Also loads `proto_gen`, `proto_descriptor_gen`, custom Android instrumentation rule, and `rules_android` Java/Android rules.
- Integration role: this is the Bazel compatibility surface. Perfetto BUILD files can call `perfetto_*` macros while embedded environments redirect behavior via `PERFETTO_CONFIG.rule_overrides`.
- Risks: several macros depend on naming conventions instead of providers, especially `_proto_deps = [d for d in deps if d.endswith("_protos")]`; misnamed targets will fail. `_merge_dicts` only supports string/bool/list/select types. `perfetto_android_jni_library` rewrites target names and restricts compatibility to Android, which can surprise callers.
- Study notes: read this file together with `standalone/perfetto_cfg.bzl`; the config struct explains why these wrappers exist. The `perfetto_label()` helper is also key for standalone vs embedded label resolution.

## `sources/perfetto/bazel/run_ait_with_adb.bzl`
- Purpose: custom Bazel `test` rule that turns an app APK plus test APK into an executable shell test driver using `adb`.
- Important symbols/configuration: `_get_apk_info()` abstracts over `ApkInfo` vs `StarlarkApkInfo`; `_android_instrumentation_test_impl()` expands a shell template and assembles runfiles; hidden attrs bind `adb`, `aapt2`, and the shell template.
- Dependencies: requires Android build providers from `rules_android`, uses `@androidsdk` tool labels, and depends on `run_ait_with_adb.sh` as the template payload.
- Integration role: lets Bazel run Android instrumentation tests outside Tradefed by materializing a runnable host-side script.
- Risks: template substitution key `%%appt2_tool_path%%` preserves a spelling inconsistency with `aapt2`; safe only if template matches exactly. The rule assumes signed APKs are present on the providers and that the exec environment can talk to a connected device.
- Study notes: the custom rule is thin; most runtime behavior lives in the shell template.

## `sources/perfetto/bazel/run_ait_with_adb.sh`
- Purpose: host-side script template for installing an app and test APK on a device and invoking `am instrument`.
- Important behavior: accepts at most one Bazel `--test_arg`, `--adb_flags=...`; extracts package names with `aapt2 dump packagename`; uninstalls old packages, installs fresh APKs, runs `androidx.test.runner.AndroidJUnitRunner`, and fails on common failure strings.
- Dependencies: relies on substituted paths for `adb`, `aapt2`, APKs, plus a live connected Android device/emulator.
- Integration role: executable produced by `android_instrumentation_test` rule; effectively the runtime harness for Bazel Android instrumentation tests.
- Risks: output parsing is string-based and intentionally partial. `filter_adb_output()` only strips known daemon/version-noise lines. The TODO notes lack of structured `am instrument -r` parsing. Quoted/unquoted handling of `ADB_FLAGS` is deliberate but shell-fragile if unexpected quoting is passed through Bazel.
- Study notes: package uninstall tolerates `DELETE_FAILED_INTERNAL_ERROR` as “not installed”; that is a notable policy decision rather than generic adb behavior.

## `sources/perfetto/bazel/standalone/BUILD`
- Purpose: exports `perfetto_cfg.bzl` from the standalone Bazel config package.
- Important configuration: only `exports_files(["perfetto_cfg.bzl"])`.
- Dependencies/integration: used by `perfetto_cfg_ext.bzl`, which symlinks this file into generated `@perfetto_cfg`.
- Risks: none visible beyond the file being a single export point.
- Study notes: this file matters only because Bazel repository rules need a targetable source path.

## `sources/perfetto/bazel/standalone/perfetto_cfg.bzl`
- Purpose: standalone definition of the `PERFETTO_CONFIG` struct that parameterizes the Bazel macro layer.
- Important symbols/configuration: `root = "//"`, third-party dep label mappings, per-dependency copts, visibility policy, `rule_overrides`, and default `-std=c++17` in `default_cxxopts`. Java proto is explicitly `_noop_override`; skill rules default to `None`.
- Dependencies: points at local build-config/version/platform targets and external repos like `@perfetto_dep_zlib`, `@re2`, `@com_google_protobuf`, `@perfetto_maven`.
- Integration role: all `perfetto_*` macros in `rules.bzl` consult this struct to resolve labels and choose override behavior. It is the main portability seam between standalone Bazel and alternate embedding environments.
- Risks: comments explicitly document override expectations; if embedders do not supply compatible targets, failures will be broad because many wrappers depend on this struct. The typo “invidivual” is harmless, but the semantics around `None` vs `_noop_override` matter.
- Study notes: this file is effectively the contract for Bazel embedding. Read it before reading BUILD targets.

## `sources/perfetto/build_overrides/build.gni`
- Purpose: tiny GN override file that distinguishes standalone Perfetto from Chromium-tree builds.
- Important configuration: sets `build_with_chromium = false` and warns not to declare other variables here.
- Dependencies/integration: imported implicitly by GN conventions when present; top-level `BUILD.gn` branches on `build_with_chromium`.
- Risks: comments imply Chromium uses a different absolute-path override mechanism, so this file must stay minimal to avoid drift.
- Study notes: this is a build-mode flag injection point, not a general config file.

## `sources/perfetto/buildtools/BUILD.gn`
- Purpose: large standalone/generator-only GN file vendoring and configuring third-party libraries, test frameworks, toolchain pieces, and codegen tools needed by Perfetto.
- Important configuration: begins with `assert(perfetto_build_standalone || is_perfetto_build_generator)` and a strict `_buildtools_visibility` fence to prevent direct deps from normal source targets. Defines many `config`, `source_set`, `static_library`, and `executable` targets for gtest/gmock, Abseil, protobuf/upb/protoc, libc++/libc++abi/libunwind, benchmark, sqlite, zlib/zstd/lzma, libunwindstack, expat, linenoise, libfuzzer, LLVM demangle, gRPC helpers, OpenCSD, RE2, and PCRE2.
- Dependencies: imports GN settings from `../gn/perfetto.gni`, libc++, and sanitizers configs; many targets depend on `//gn:default_deps`. Several targets are feature-gated: `enable_perfetto_grpc`, `enable_perfetto_etm_importer`, `enable_perfetto_re2`, `enable_perfetto_pcre2`, `use_custom_libcxx`, `use_libfuzzer`, `perfetto_use_system_sqlite`.
- Integration role: this is the hermetic third-party build layer for standalone GN builds, including bundled `protoc` on the host toolchain and ABI/runtime components such as custom libc++.
- Risks: very high maintenance surface. Comments note version-specific workarounds, warning suppressions, sanitizer exclusions, output-name hacks (`libc++_perfettto`), and conflicts such as Abseil `FLAGS_v`. This file likely needs manual sync with upstream third-party versions and platform quirks.
- Study notes: treat it as several subsystems: testing, protobuf toolchain, runtime/stdlib, compression/parsing libs, unwind/demangle libs, and optional feature libraries. The comments are as important as the source lists because they explain why vendoring choices differ by platform.

## `sources/perfetto/buildtools/expat/include/BUILD`
- Purpose: Bazel header-only wrapper exposing `expat_config.h`.
- Important configuration: `cc_library(name = "expat_config", hdrs = ["expat_config.h"], includes = ["."])` with public visibility.
- Dependencies/integration: provides the generated-style config header to Bazel consumers that need Expat compile-time feature macros.
- Risks: the header contents are platform-assumptive; public visibility makes that config easy to consume in unintended contexts.
- Study notes: this is a Bazel-side counterpart to GN’s expat configuration concerns.

## `sources/perfetto/buildtools/expat/include/expat_config.h`
- Purpose: checked-in Expat configuration header, apparently generated from autotools inputs and then vendored.
- Important configuration: hardcodes little-endian `BYTEORDER 1234`, Expat version `2.6.2`, feature macros such as `XML_CONTEXT_BYTES 1024`, `XML_DEV_URANDOM`, `XML_DTD`, `XML_GE`, `XML_NS`, and host-availability macros for common POSIX headers/syscalls.
- Dependencies: intended for Expat compilation; the companion Bazel `expat_config` target exposes it.
- Integration role: supplies compile-time platform/config assumptions without running `configure`, enabling hermetic builds.
- Risks: because it is pre-generated, it may be wrong for some non-POSIX or big-endian targets. Several optional randomness macros are commented out, so behavior depends on this frozen snapshot rather than live detection.
- Study notes: this file is ABI-relevant because parser features and platform paths are chosen at compile time here.
