# Research: sources/gcc/libffi/testsuite/emscripten/build-tests.sh

## Purpose
Build helper for bundling a directory of libffi test programs into one Emscripten module and browser harness. It is aimed at running many `libffi.call`-style tests inside a shared JS/Wasm artifact.

## Important APIs/Data Structures
- Environment variables: `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `EXTRA_CFLAGS`, `EXTRA_CXXFLAGS`, `EXTRA_LD_FLAGS`.
- Emscripten toolchain commands: `emcc` and `em++`.
- The script rewrites each test `main` symbol to `test__<filename>` via `sed -i`.

## Control Flow
- Verifies `emcc` exists, enables `set -e`, then changes into the target test directory passed as `$1`.
- Exports include/library paths pointing at `../../target`.
- Renames all `main` functions so multiple test objects can be linked together.
- Compiles every `*.c` and `*.cc` source into an object, links them into `test.js`, and copies `test.html` from the shared Emscripten directory.

## Dependencies
- Prebuilt libffi headers and static library in `../../target/include` and `../../target/lib`.
- Shell utilities `ls`, `sed`, `bash`, and `cp`.
- Emscripten link flags such as `-sMODULARIZE`, `-sMAIN_MODULE`, and `-sWASM_BIGINT`.

## Integration Points
- Produces the module that `test_libffi.py` and `conftest.py` load in Selenium-driven browser tests.
- Assumes test sources use the normal libffi testsuite `main` entry pattern.
- Links against `-lffi` from the Emscripten cross-built target tree.

## Risks
- The `sed` replacement is purely textual; any incidental use of `main` in source text is also renamed.
- `ls *.cc` can fail in shells with `set -e` if a directory has no C++ tests.
- All objects are linked into one module, so symbol collisions outside `main` would surface here.

## Test/Build Signals
- Fails immediately if `emcc` is missing or compilation/linking returns nonzero.
- Output artifacts are `test.js` and a copied `test.html`.
- The exported link flags (`EXPORT_ALL`, `MODULARIZE`, `WASM_BIGINT`) are explicit indicators that downstream JS tests expect reflective access to compiled symbols.
