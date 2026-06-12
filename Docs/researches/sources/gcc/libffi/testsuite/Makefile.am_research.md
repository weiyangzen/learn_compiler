# Research: sources/gcc/libffi/testsuite/Makefile.am

## Purpose
This Automake file defines how the libffi testsuite is packaged and run under DejaGNU. It lists the distributed test assets, configures site-specific DejaGNU settings, and declares cleanup behavior for generated test artifacts.

## Important APIs/data structures
- `AUTOMAKE_OPTIONS = foreign dejagnu`: enables DejaGNU-aware automake generation.
- `EXTRA_DEJAGNU_SITE_CONFIG=../local.exp`: points the testsuite at shared DejaGNU site configuration.
- `CLEANFILES = *.exe core* *.log *.sum`: cleanup targets for common test outputs.
- `EXTRA_DIST`: a long manifest of distributed test sources, harness scripts, `.exp` drivers, Emscripten helpers, and sub-suite assets (`libffi.call`, `libffi.closures`, `libffi.complex`, `libffi.go`, `libffi.threads`, and third-party-style `libffi.bhaible` content).

## Control flow
The file itself has no runtime logic, but it drives build-system control flow. Automake uses it to generate `Makefile.in`, package all listed tests into distribution tarballs, and wire `make check` into the DejaGNU harness using the configured site file.

## Dependencies
- Depends on Automake and DejaGNU.
- References shared `../local.exp` configuration and numerous `.exp` harness files under the testsuite tree.
- Includes Emscripten-specific scripts and HTML assets, indicating non-native test runners are supported.

## Integration points
This file is the build-system entry for the tests that validate the backend files in this subset. The presence of suites for calls, closures, complex numbers, Go closures, threads, and Emscripten means changes in `tramp.c`, `types.c`, `wasm/ffi.c`, and the various architecture backends should be judged partly by whether the appropriate sub-suites still run.

## Risks
Because the file is mostly declarative, the main risk is omission: adding new tests or support assets without updating `EXTRA_DIST` can produce incomplete source distributions or broken out-of-tree checks. The large Emscripten-related manifest also means wasm support has nontrivial external harness dependencies.

## Test/build signals
This file is itself a test/build signal source. The range of distributed suites shows the expected validation surface: ABI calls, closures, complex values, Go integration, threading, and Emscripten-specific behavior. Successful `automake` processing and DejaGNU execution are the immediate build indicators.
