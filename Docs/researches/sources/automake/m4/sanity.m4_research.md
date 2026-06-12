# Research: sources/automake/m4/sanity.m4

## Purpose
`sanity.m4` performs environment sanity checks during configure, focusing on timestamp resolution, `ls -t` correctness, generated-file freshness, and safe directory naming.

## Important APIs/Data Structures
- Macros: `_AM_SLEEP_FRACTIONAL_SECONDS`, `_AM_FILESYSTEM_TIMESTAMP_RESOLUTION`, and `AM_SANITY_CHECK`.
- Cache variables: `am_cv_sleep_fractional_seconds` and `am_cv_filesystem_timestamp_resolution`.
- Temporary probe files: `conftest.ts1`, `conftest.ts2`, `conftest.ts3`, `conftest.mk`, and `conftest.file`.

## Control Flow
- `_AM_SLEEP_FRACTIONAL_SECONDS` checks whether subsecond `sleep` is supported.
- `_AM_FILESYSTEM_TIMESTAMP_RESOLUTION` probes timestamp granularity by modifying existing files, validating `ls -t` ordering, and optionally checking whether `make` notices subsecond timestamp differences.
- `AM_SANITY_CHECK` rejects unsafe working-directory and `srcdir` names, ensures newly created files are not older than distributed files, and may sleep before `config.status` finalization so generated files become strictly newer than `configure`.

## Dependencies
- Depends on external `sleep`, `ls`, `grep`, `rm`, `make`, and `expr`.
- Required by `m4/init.m4`.
- Assumes configure can create and remove probe files in the build tree.

## Integration Points
- This macro is one of the earliest checks in `AM_INIT_AUTOMAKE`, so it gates the rest of Automake initialization.
- Its filesystem-resolution result informs how long Automake may need to sleep to preserve timestamp ordering.
- It protects downstream generated-file logic and rebuild triggers from broken host environments.

## Risks
- The probes intentionally exercise subtle filesystem and make behavior; platform-specific edge cases are likely.
- The logic around subsecond resolution, FAT-like filesystems, and old `make` implementations is complex and easy to regress.
- False positives are costly because this macro can block configure entirely.

## Test/Build Signals
- Configure output explicitly checks whether the build environment is sane and may report fatal errors for broken `ls -t`, unsafe paths, or clock/timestamp issues.
- Cached timestamp-resolution results should stabilize repeated configure runs on the same filesystem.
- Successful incremental rebuild behavior later in the build is an indirect downstream signal that these probes chose safe assumptions.
