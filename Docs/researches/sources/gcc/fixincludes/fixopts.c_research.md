# Research: sources/gcc/fixincludes/fixopts.c

## Purpose
`fixopts.c` loads `fixincludes` runtime options from environment variables. It is the narrow bootstrap layer that turns the declarative `ENV_TABLE` in `fixlib.h` into initialized globals and sets test mode.

## Important APIs/Data Structures
- Global state:
  `verbose_level` defaults to `VERB_PROGRESS`.
  `fixinc_mode` defaults to `TESTING_OFF`.
- Environment-backed globals are materialized by expanding `ENV_TABLE`.
- `initialize_opts(void)`: exported initializer that reads environment variables and sets `fixinc_mode`.
- `show_not_def(const char *vname)`: error-report helper for missing required variables.

## Control Flow
1. `initialize_opts` expands `ENV_TABLE`, calling `getenv` for each declared variable.
2. Required variables trigger `show_not_def` if absent.
3. Optional `TEST_MODE=true` switches `fixinc_mode` to `TESTING_ON`.
4. Later, `fixincl.c::initialize` interprets the loaded `VERBOSE` string into the final enum.

## Dependencies
- Includes `fixlib.h` for `ENV_TABLE`, enums, and exit/reporting utilities.
- Uses standard C library functions `getenv`, `strcmp`, `fprintf`, and `exit`.

## Integration Points
- Called from `fixincl.c::initialize` before regex compilation and file processing.
- Supplies globals consumed broadly by `fixincl.c`, `fixlib.c`, and `fixtests.c`.
- `TEST_MODE` changes behavior in `run_compiles` and checksum tests, so this file gates test-harness semantics.

## Risks
- Environment names are the interface; renaming entries in `ENV_TABLE` breaks external scripts such as `fixinc.sh`.
- `TEST_MODE` only recognizes the literal string `true`, so variant truthy values are ignored.
- Missing required variables are fatal, which is correct but brittle if launcher scripts drift.

## Test/Build Signals
- Successful startup depends on `initialize_opts` finding the required environment variables.
- Test-mode behavior is observable through `fixincludes` regression fixtures, especially replacement and checksum-driven fixes.
- Build signal is simple compilation against `fixlib.h`; runtime signal is immediate failure text if configuration is incomplete.
