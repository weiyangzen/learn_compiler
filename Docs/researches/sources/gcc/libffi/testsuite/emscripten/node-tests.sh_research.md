# Research: sources/gcc/libffi/testsuite/emscripten/node-tests.sh

## Purpose
Run the native libffi testsuite through the Emscripten/Node cross-build path. Unlike `build-tests.sh`, this path drives the existing `make check` DejaGnu flow rather than bundling browser modules manually.

## Important APIs/Data Structures
- Environment variables: `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `CHOST`, `EXTRA_CONFIGURE_FLAGS`, `EXTRA_TEST_LDFLAGS`.
- Build commands: `autoreconf`, `emconfigure ./configure`, `make`, `emmake make check`.
- `RUNTESTFLAGS` is injected so DejaGnu sees the Emscripten-oriented link flags.

## Control Flow
- Ensures `emcc` is installed.
- Exports Wasm-friendly compilation and link flags, including exported `_main/_malloc/_free`, table growth, assertions, exception handling, and `WASM_BIGINT`.
- Re-runs autotools, configures a static-only Emscripten build, then builds libffi.
- Executes `emmake make check` with `EMMAKEN_JUST_CONFIGURE=1`; on failure it dumps `testsuite/libffi.log`.

## Dependencies
- Emscripten toolchain and Node-compatible generated JS runtime.
- Autotools-generated configure infrastructure.
- DejaGnu test harness through `make check`.

## Integration Points
- Shares the same configure switches as the other Emscripten scripts, but integrates at the standard testsuite entry point.
- Bridges Emscripten link flags into `LDFLAGS_FOR_TARGET` for downstream test links.
- Uses the source tree's normal `testsuite/libffi.log` as the failure artifact.

## Risks
- It regenerates build-system files in-place, which can be noisy in a checked-out source tree.
- Success depends on the DejaGnu harness understanding the Emscripten-generated target binaries.
- The script name suggests Node execution, but the actual runtime wiring is implicit in the make/check harness rather than spelled out here.

## Test/Build Signals
- `config.log` is emitted on configure failure.
- `testsuite/libffi.log` is emitted on test failure.
- A passing run proves both the Emscripten build and the traditional `make check` path are compatible.
