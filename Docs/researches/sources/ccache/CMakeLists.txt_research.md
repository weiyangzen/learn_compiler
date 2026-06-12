# Research: sources/ccache/CMakeLists.txt

## Purpose
This is the root CMake entry point for ccache. It defines language standards and minimum compiler policy, enables project-wide modules, selects optional features, wires source and documentation subdirectories, creates the `ccache` executable, and sets up tests, install targets, formatting targets, and configuration summaries.

## Important APIs/Data Structures
- Core CMake commands include `project`, `enable_language`, `set`, `option`, `include`, `add_subdirectory`, `add_executable`, `target_link_libraries`, `install`, and `add_custom_target`.
- Build options such as `ENABLE_IPO`, `REDIS_STORAGE_BACKEND`, `HTTP_STORAGE_BACKEND`, `ENABLE_TESTING`, and `ENABLE_DOCUMENTATION` are the main user-tunable configuration surface.
- Imported helper modules like `CcacheVersion`, `Utils`, `Dependencies`, `CodeAnalysis`, `StandardWarnings`, and `EnableCcache` encapsulate most nontrivial policy.
- On Windows, an object library `ccache_win32_manifest` is created from the generated `version.rc` resource and linked into the executable.

## Control Flow
- Configuration starts by declaring the project, language set, standards, and compile-command export.
- It then enforces minimum supported compiler versions with a fail-fast `message(FATAL_ERROR)` block.
- Version/origin detection feeds `CCACHE_DEV_MODE`, which defaults on for git/CI builds and off for release tarballs.
- A sequence of included modules establishes build type defaults, linker selection, dependency resolution, code analysis settings, and generated config/version files.
- Source directories are added, the `ccache` executable is defined and linked against framework/settings targets, documentation and installation targets are added, and finally optional tests and convenience targets like `check`, `format`, and `check_format` are declared.
- The file ends by printing a human-readable configuration summary including enabled storage backends and dependency status.

## Dependencies
- Depends on a substantial local CMake module ecosystem under `cmake/`, plus subdirectories `src/third_party`, `src/ccache`, `doc`, `unittest`, and `test`.
- Assumes CMake 3.18+, a C99 compiler, and a C++20 compiler meeting the documented version floor.
- Optional behavior depends on platform features such as ASM, MSVC resource handling, IPO, and external backend libraries.

## Integration Points
- This file is the hub where CI workflows, developer local builds, packaging, static analysis, docs generation, and tests all converge.
- The options it declares are consumed by GitHub workflows and helper scripts through `CMAKE_PARAMS`.
- The `check`, `format`, and `check_format` targets provide stable entry points for both humans and automation.

## Risks
- Because much logic is factored into included modules, changing include order can have non-obvious effects on flags, dependency detection, or generated files.
- Compiler minimum-version policy is centralized here; relaxing or tightening it impacts both users and CI matrices immediately.
- Platform-specific branches for Windows manifests, ASM language enablement, and IPO can regress rarely tested environments if modified casually.

## Test/Build Signals
- `ENABLE_TESTING` and the custom `check` target encode the project's intended build-validation path.
- Exporting `compile_commands.json` and including `CodeAnalysis` are strong signals that tooling support is a first-class concern.
- The final configuration summary is a useful build-time observability signal for backend enablement and dependency resolution.
