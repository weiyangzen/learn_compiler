# Research: sources/gcc/libffi/testsuite/emscripten/build.sh

## Purpose
Cross-build bootstrap for libffi itself under Emscripten. It configures and installs a static Wasm-targeted libffi into a local `target/` prefix that later test scripts reuse.

## Important APIs/Data Structures
- Command-line flag: `--debug`, which appends `-DDEBUG_F` to `CFLAGS`.
- Environment variables: `TARGET`, `CFLAGS`, `CXXFLAGS`, `CPATH`, `PKG_CONFIG_PATH`, `EM_PKG_CONFIG_PATH`, `CHOST`.
- Build commands: `autoreconf`, `emconfigure ./configure`, `make install`.

## Control Flow
- Rejects execution if `emcc` is unavailable.
- Creates `target/`, parses `--debug`, and prepares cross-build include/pkg-config paths.
- Sets `CHOST` from `${TARGET_HOST}-unknown-linux` for the Emscripten configure triplet.
- Regenerates autotools files, configures libffi for static-only output, runs `make install`, then copies `fficonfig.h` and `include/ffi_common.h` into the install include tree.

## Dependencies
- Autotools tooling (`autoreconf`, configure script support).
- Emscripten wrappers (`emconfigure`).
- A valid `TARGET_HOST` environment value from the surrounding test harness.

## Integration Points
- Produces `target/include` and `target/lib`, which `build-tests.sh` and browser/Node test invocations consume.
- Disables docs, shared libs, raw API, builddir, and multi-OS directory behavior to simplify the cross-build layout.
- Copies generated configuration headers into the installed include prefix because downstream test builds include them directly.

## Risks
- `CHOST` construction assumes the calling environment supplies a consistent `TARGET_HOST`.
- The script mutates the source tree with regenerated autotools output.
- Static-only configuration means it does not exercise shared-library packaging or loader integration.

## Test/Build Signals
- `set -e` makes configure or install failures immediate.
- A successful run leaves a populated `target/` prefix with headers, pkg-config metadata, and `libffi`.
- The explicit header copies are a strong signal that test compilation expects those files outside the default install set.
