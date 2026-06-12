# Research: sources/automake/m4/tar.m4

## Purpose
`tar.m4` determines how the host can create and extract release tarballs in a requested format (`v7`, `ustar`, or `pax`) and substitutes shell commands Automake's dist rules can use.

## Important APIs/Data Structures
- Public internal macro: `_AM_PROG_TAR(FORMAT)`.
- Substitutions: `AMTAR`, `am__tar`, and `am__untar`.
- Cache variables like `am_cv_prog_tar_ustar` retain the selected tool backend.
- Candidate backends include `gnutar`, `plaintar`, `pax`, `cpio`, and `none`.

## Control Flow
- The macro always defines legacy `AMTAR`, then branches on the requested format.
- For `ustar`, it first checks whether the current UID and GID fit the format limits; failing that, it disables candidate tools.
- It iterates through candidate backends, constructs matching tar/untar commands, and for uncached runs actually archives and extracts a dummy directory to confirm round-trip correctness.
- Once a working tool is found, it caches the backend and substitutes the command templates.

## Dependencies
- Depends on `AM_RUN_LOG`, external tools such as `tar`, `gnutar`, `gtar`, `pax`, `cpio`, `id`, `grep`, `mkdir`, and `rm`.
- Required by `m4/init.m4` and implicitly by `m4/optional.m4` through `am__tar`.
- Consumed during configure generation and later by `make dist`.

## Integration Points
- Generated dist rules use `@am__tar@` and `@am__untar@` to build release archives portably.
- `AM_INIT_AUTOMAKE` selects tar format based on options and falls back to `ustar`.
- Optional archive formats in `optional.m4` rely on the tar stream emitted here before piping into compressors.

## Risks
- Archive portability across old tools is the central concern; the probe must remain conservative.
- UID/GID limits for `ustar` are a subtle but real release risk, especially on systems with large numeric IDs.
- Backend detection is cached, so stale cache values can mask environment changes across configure runs.

## Test/Build Signals
- Configure output reports how to create the requested tar format.
- `make dist` succeeding and producing extractable archives is the main integration signal.
- The dummy round-trip archive test inside the probe is a strong early validation path.
