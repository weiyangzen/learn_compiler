# Research: sources/gcc/libffi/testsuite/Makefile.in

## Purpose
Generated Automake input for the libffi testsuite. It packages test assets, defines `make check` behavior, and bridges libffi's build tree into DejaGnu/Expect-driven execution.

## Important APIs/Data Structures
- `AUTOMAKE_OPTIONS = foreign dejagnu` enables Automake generation with DejaGnu conventions.
- `EXTRA_DIST` enumerates shipped test sources, harness scripts, and `.exp` files, including the `emscripten/`, `libffi.call/`, and `libffi.bhaible/` assets in this work item.
- `check-DEJAGNU` shells out to `$(RUNTEST)` with `$(RUNTESTFLAGS)`.
- `site.exp` is generated from Makefile variables plus `../local.exp`.

## Control Flow
- `make check` expands to `check-am`, then `check-DEJAGNU`.
- `check-DEJAGNU` exports `srcdir` and `EXPECT`, verifies `runtest` availability, then runs the configured DejaGnu tool list.
- `site.exp` is rebuilt before test execution so DejaGnu sees the current source, object, build, host, and target triplets.

## Dependencies
- Automake-generated variables from the top-level configure step.
- DejaGnu and Expect (`$(RUNTEST)`, `$(EXPECT)`).
- Extra site config from `../local.exp`.
- Individual `.exp` harnesses and test sources listed in `EXTRA_DIST`.

## Integration Points
- Consumes top-level configure outputs such as `build_triplet`, `host_triplet`, and `target_triplet`.
- Distributes the Emscripten helper scripts and the BHAIBLE tests as part of the normal testsuite payload.
- Produces `*.sum` and `*.log` files that higher-level CI and packagers inspect.

## Risks
- It is generated; manual edits are fragile and can be overwritten by Automake regeneration.
- Test behavior is highly environment-sensitive because `site.exp` bakes in build/host/target state.
- Missing `runtest` degrades to a warning rather than a hard configure-time failure.

## Test/Build Signals
- `CLEANFILES = *.exe core* *.log *.sum` shows the expected test artifacts.
- `distclean-DEJAGNU` removes `site.exp`, `site.bak`, and per-tool logs/summaries.
- Successful execution depends on `check-DEJAGNU` returning zero after the per-tool `runtest` loop.
