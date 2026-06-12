# Research: sources/gcc/fixincludes/fixlib.h

## Purpose
`fixlib.h` is the shared contract for the `fixincludes` subsystem. It defines the environment-variable interface, core descriptor types for fixes and tests, verbosity/test-mode enums, portability macros, and the exported helper APIs used by `fixincl.c`, `fixlib.c`, `fixopts.c`, `fixtests.c`, `procopen.c`, and `server.c`.

## Important APIs/Data Structures
- `ENV_TABLE`: declarative list of required and optional environment variables such as `TARGET_MACHINE`, `INPUT`, `DESTDIR`, and `TEST_MODE`.
- `tTestDesc`: describes one applicability test with a `te_test_type`, original test text, and optional compiled regex.
- `tFixDesc`: central fix descriptor carrying the fix name, filename patterns, machine filters, tests, patch arguments, and bit flags.
- `FD_*` flags: distinguish shell-script fixes, compiled subroutine fixes, replacement fixes, machine-negated filters, and pre-skipped fixes.
- Exported APIs: `compile_re`, `apply_fix`, `run_test`, `mn_get_regexps`, `initialize_opts`, `load_file_data`, and process helpers such as `system_with_shell`.

## Control Flow
This header has no runtime flow of its own. Its main control role is compile-time configuration:
- `ENV_TABLE` is expanded differently in `fixopts.c`, `fixlib.h`, and `fixtests.c` to declare, define, and validate environment-backed globals.
- `UNLOAD_DATA()` chooses `munmap` or `free` depending on `HAVE_MMAP_FILE`.
- `system_with_shell` is either a real MinGW wrapper or a macro alias to `system`.

## Dependencies
- Pulls in `config.h`, `system.h`, `signal.h`, `xregex.h`, and `libiberty.h`.
- Depends on Autoconf feature macros such as `HAVE_MMAP_FILE`.
- Assumes `fixincl.x` will provide `fixDescList`, `FIX_COUNT`, and related generated data consumed through these types.

## Integration Points
- `inclhack.def` and AutoGen generate fix tables that must match `tFixDesc` and `tTestDesc`.
- `fixincl.c` uses the flag bits, enums, and environment globals to decide which fixes to compile and run.
- `fixtests.c` plugs custom predicate functions into `run_test` through the `TT_FUNCTION` test type.

## Risks
- This file is effectively ABI for the internal `fixincludes` components; changing descriptor layout or flag semantics can silently desynchronize generated `fixincl.x` data from runtime code.
- The environment contract is rigid: required variables missing at runtime cause immediate termination.
- Platform conditionals (`__MINGW32__`, `HAVE_MMAP_FILE`) alter semantics enough that cross-platform regressions can hide here.

## Test/Build Signals
- Build-time signals come from successful compilation of every consumer against the shared enums, structs, and macros.
- Runtime signals surface when `initialize_opts` rejects missing required environment variables or when `UNLOAD_DATA()` mismatches allocation mode.
- The header’s shape is indirectly validated by `fixincl -v`, generated fix execution, and the `tests/base/...` expected-header fixtures.
