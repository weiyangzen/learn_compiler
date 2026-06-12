# Research: sources/automake/m4/optional.m4

## Purpose
`optional.m4` lets projects opt into "build the archive format if the tool exists, skip it otherwise" behavior for selected `make dist` formats such as `dist-xz`, `dist-zip`, or `dist-shar`.

## Important APIs/Data Structures
- Public macro: `AM_OPTIONAL_AUTOMAKE(OPTIONS)`.
- Internal macros: `_AM_OPTIONAL_AUTOMAKE_ONE`, `_AM_OPTIONAL_RULE`, `_AM_OPTIONAL_TAR`, `_AM_OPTIONAL_ZIP`, and `_AM_OPTIONAL_SHAR`.
- Substituted variables: `am__optional_<tool>`.
- Appended make targets include `am--optional-dist-<tool>` and `am--optional-rm-<tool>`.

## Control Flow
- `AM_OPTIONAL_AUTOMAKE` iterates over whitespace-separated options and dispatches each through `_AM_OPTIONAL_AUTOMAKE_ONE`.
- Each supported option expands to an `_AM_OPTIONAL_*` helper that performs `AC_CHECK_PROG`, substitutes the result, and registers an `AC_CONFIG_COMMANDS` hook.
- That hook appends dist and cleanup rules to the top-level makefile only if the required tool was found during configure.
- The emitted make recipes build the archive when the tool remains available and otherwise print a skip message without failing `make dist`.

## Dependencies
- Depends on `AC_CHECK_PROG`, `AC_CONFIG_COMMANDS`, and on `am__tar` from `m4/tar.m4`.
- External tools may include `bzip2`, `bzip3`, `xz`, `lzip`, `zstd`, `compress`, `zip`, `shar`, and `gzip`.
- Uses `rm` and shell heredocs when appending make rules.

## Integration Points
- Intended to be called from `configure.ac` as an Automake option companion.
- Extends top-level makefiles after configuration rather than by changing Automake's static templates alone.
- Interacts with dist/dist-all and `distcleancheck` targets to keep optional artifacts out of `$(DIST_ARCHIVES)` while still cleaning them.

## Risks
- Appending rules into generated makefiles is powerful but brittle if file names or makefile conventions change.
- Configure-time tool presence and build-time tool presence can diverge; the emitted recipes explicitly handle that but the split still adds complexity.
- Unknown options only warn and are ignored, which is user-friendly but can hide typos.

## Test/Build Signals
- Configure should record found optional tools and append matching rules to the top-level makefile.
- `make dist` should build available optional archives and print skip messages for unavailable ones without failing.
- `distcleancheck` should remove the optional artifacts listed by the appended cleanup rules.
