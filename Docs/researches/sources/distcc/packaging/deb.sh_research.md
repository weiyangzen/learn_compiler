# Research: sources/distcc/packaging/deb.sh

## Purpose
`deb.sh` is a small conversion wrapper that takes already-built RPMs and produces Debian packages using `alien`. It is part of distcc’s packaging workflow rather than the core build system.

## Important APIs/Data Structures
- Positional arguments:
  - `$1` -> `PACKAGE`
  - `$2` -> `VERSION`
  - Remaining arguments -> RPM file paths to convert.
- External tools invoked:
  - `fakeroot`
  - `alien -c -k -v`
  - `ls`

## Control Flow
- The script captures the package name and version, then shifts them off the argument list.
- It removes any pre-existing `.deb` files in the current directory whose names match the package/version pattern to avoid mixing old outputs with the new run.
- It iterates over each remaining RPM argument and runs `fakeroot alien -c -k -v "$file"` to convert it into a Debian package while preserving version metadata.
- After conversion, it prints the current directory and lists all generated `.deb` files.

## Dependencies
- Requires `/bin/sh -e`, so any failing command aborts the script immediately.
- Depends on external packaging tools `fakeroot` and `alien`, and on being run from the `packaging` directory as indicated by the comments.
- Assumes RPM inputs already exist; this script does not build them.

## Integration Points
- Naturally follows `sources/distcc/packaging/rpm.sh` or any other RPM build step that produces package artifacts for conversion.
- The RPM spec’s changelog explicitly mentions Debian packages being built “using alien,” which matches this helper’s role.
- Its outputs feed downstream Debian-style distribution or release-upload steps.

## Risks
- `alien` performs format conversion rather than native Debian packaging, so maintainer scripts, dependencies, and policy details may not translate cleanly.
- The cleanup pattern can remove prior `.deb` files for the same package/version in the working directory even if they were produced by a different process.
- Because the script assumes the current directory convention rather than enforcing it, running from the wrong directory can create or delete files in unexpected locations.

## Test/Build Signals
- Successful conversion leaves `.deb` artifacts in the working directory and prints them via `ls *.deb`.
- Any missing `alien`/`fakeroot` dependency or failed conversion terminates the script because of `set -e`, making failures visible immediately in packaging automation.
