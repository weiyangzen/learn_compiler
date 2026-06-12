# Research: sources/distcc/include_server/test_data/distcc/src/util.h

## Purpose
Declares assorted distcc utility functions for load inspection, argv scanning, path handling, process behavior, and small string helpers.

## Important APIs/Data Structures
- System/process helpers: `dcc_getcurrentload`, `dcc_getloadavg`, `dcc_exit`, `dcc_ignore_sigpipe`, `dcc_get_proc_stats`, `dcc_get_disk_io_stats`.
- Path and environment helpers: `dcc_gethostname`, `dcc_trim_path`, `dcc_set_path`, `dcc_abspath`, `dcc_get_dns_domain`, `dcc_getenv_bool`.
- String/argv helpers: `argv_contains`, `str_startswith`, `str_equal`, `dcc_dup_part`, `dcc_tokenize_string`, optional `strlcpy`.

## Control Flow
This is a declaration header. Callers use the utilities opportunistically throughout distcc setup and execution flows.

## Dependencies
Includes `<setjmp.h>` and uses `NORETURN` from `distcc.h`.

## Integration Points
`distcc.c` uses several utilities directly, including `dcc_find_basename`, `dcc_ignore_sigpipe`, and `dcc_exit` through headers linked from `distcc.h`.

## Risks
The header mixes unrelated concerns, so it encourages a broad “misc utilities” dependency surface. It also relies on transitive includes for things like `strcmp`.

## Test/Build Signals
As fixture input it broadens type and prototype coverage with small helper APIs and macro definitions.
