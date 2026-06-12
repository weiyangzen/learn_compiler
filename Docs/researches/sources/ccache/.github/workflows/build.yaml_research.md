# Research: sources/ccache/.github/workflows/build.yaml

## Purpose
This file is ccache's primary CI and release workflow. It builds and tests the project across a broad OS/compiler matrix, produces release binaries for multiple targets, runs formatting and spelling checks, assembles release artifacts, and optionally publishes GitHub releases from tags.

## Important APIs/Data Structures
- Workflow triggers include `push`, `pull_request`, and `workflow_dispatch` with optional `test_tag`.
- Global `env`, `defaults.run.shell`, and `permissions` establish shared CI behavior.
- Major job families are `build_and_test`, `build_and_test_msys`, `build_documentation`, architecture-specific binary builders, `windows_tests`, `specific_tests`, `build_release`, `create_release`, `check_format`, and `spelling`.
- Matrix entries encode OS, compiler, version, toolchain, test mode, sanitizer mode, packaging mode, and special-case build parameters.
- Environment variables such as `CMAKE_GENERATOR`, `CMAKE_PARAMS`, `RUN_TESTS`, `SPECIAL`, and `TEST_CC` are the main control surface passed into helper scripts like `ci/build` and `ci/build-binary`.

## Control Flow
- Standard CI starts by installing platform-specific dependencies, checking out the source, then delegating most build/test logic to repository scripts.
- Linux, macOS, MSYS2, and Windows each have custom setup phases reflecting toolchain availability and runtime constraints.
- Separate binary-building jobs cross-compile or container-build release artifacts for glibc, musl, Darwin, and Windows targets, then upload artifacts for later assembly.
- `specific_tests` runs focused configurations such as 32-bit, CUDA, Wine, sanitizers, static analysis, packaging verification, and clang-tidy.
- Once all artifact-producing jobs succeed, `build_release` downloads binaries and docs, prepares release bundles, optionally signs them, and uploads a release artifact; `create_release` turns that artifact into a draft GitHub Release when triggered by a tag or `test_tag`.
- Independent lint-style jobs run code-format and spelling checks.

## Dependencies
- Depends heavily on GitHub Actions primitives and third-party actions like `actions/checkout`, `actions/upload-artifact`, `actions/download-artifact`, `msys2/setup-msys2`, `docker/setup-qemu-action`, `actions/setup-python`, and `ilammy/msvc-dev-cmd`.
- Relies on repository helper scripts under `ci/` and local configuration such as toolchain files and formatting/spelling config.
- External system packages include cmake, ninja, redis, hiredis, zstd, compilers, CUDA setup, asciidoctor, pandoc, codespell, typos, and release-signing tools.

## Integration Points
- This workflow is the central integration point between the source tree, CMake configuration, helper scripts, release engineering, and platform support policy.
- The build jobs consume `CMakeLists.txt`, toolchain files, docs sources, test suites, and packaging scripts, so failures here can originate anywhere in the repo.
- Release creation depends on artifact naming conventions remaining stable across the producer jobs and `ci/prepare-release`.

## Risks
- The workflow is large and matrix-heavy, so drift in package names, runner availability, compiler versions, or external action behavior can break CI without any source-code changes.
- Cross-compilation and QEMU/container paths are especially fragile because they depend on external images and toolchain URLs.
- Artifact naming and downstream aggregation are tightly coupled; small renames can break release assembly late in the pipeline.
- Several jobs intentionally allow selected test failures or skip tests in edge environments, which reduces noise but can hide platform regressions.

## Test/Build Signals
- The strongest signals are the breadth of the build/test matrix and the specialized jobs covering sanitizers, static analysis, packaging verification, Windows integration tests, formatting, and spelling.
- Failure artifact upload via `ci/collect-testdir` is a built-in debugging signal for flaky or environment-specific test failures.
- Tagged or manually simulated releases exercise the full release pipeline, including archive generation and optional minisign signing.
