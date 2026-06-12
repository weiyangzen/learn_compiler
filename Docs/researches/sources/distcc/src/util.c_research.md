# Research: sources/distcc/src/util.c

## Purpose
Provides a broad grab bag of utility routines used across distcc for process exit logging, string/path helpers, environment parsing, PATH manipulation, load/memory/disk sampling, command lookup, tokenization, compatibility libc functions, and socket introspection.

## Important APIs/data structures
- Process and environment helpers: `dcc_exit()`, `dcc_getenv_bool()`, `dcc_ignore_sigpipe()`, `set_cloexec_flag()`.
- String/path helpers: `str_endswith()`, `str_startswith()`, `dcc_abspath()`, `dcc_trim_path()`, `dcc_set_path()`, `dcc_remove_if_exists()`, `dcc_dup_part()`.
- Host/system probes: `dcc_gethostname()`, `dcc_get_dns_domain()`, `dcc_getcurrentload()`, `dcc_getloadavg()`, `dcc_get_proc_stats()`, `dcc_get_disk_io_stats()`.
- Command/token helpers: `argv_contains()`, `dcc_which()`, `dcc_tokenize_string()`.
- Compatibility fallbacks: `strlcpy()`, `getline()`, `not_sd_is_socket()`.

## Control flow
Most functions are small wrappers, but several have richer flow. `dcc_get_dns_domain()` prefers `HOST`/`HOSTNAME`, validates characters, and falls back to DNS lookup. `dcc_trim_path()` walks PATH entries looking for symlinked distcc masquerade binaries and truncates PATH past the last such directory. `/proc` readers walk procfs or diskstats files to derive operational metrics. `dcc_tokenize_string()` duplicates and splits whitespace-separated tokens into a new argv array, while `not_sd_is_socket()` mirrors old systemd fd-introspection logic.

## Dependencies
Depends on many standard Unix headers plus distcc logging, exit codes, and `snprintf` portability support. In practice, many other modules depend on this file rather than the reverse.

## Integration points
This file supports daemon startup, remote compiler lookup, stats reporting, ssh transport setup, log configuration, and path sanitization. `stats.c`, `serve.c`, `traceenv.c`, `where.c`, and others all consume portions of it.

## Risks
Because the file is broad and platform-conditional, it is a regression hotspot. Several helpers are Linux-specific or `/proc`-specific. `dcc_abspath()` uses a static buffer, making it non-reentrant. `dcc_tokenize_string()` allocates a result vector but has simple whitespace semantics only. PATH-manipulation code assumes symlink contents containing `"distcc"` are sufficient to identify masquerade wrappers.

## Test/build signals
Signals include correct PATH trimming in masquerade mode, sensible stats values from `/proc`, clean compatibility builds when libc lacks `strlcpy()` or `getline()`, and consistent logging from `dcc_exit()`. Because the file is so central, many unrelated integration tests implicitly validate pieces of it.
