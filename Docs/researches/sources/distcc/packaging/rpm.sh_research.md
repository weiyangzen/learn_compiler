# Research: sources/distcc/packaging/rpm.sh

## Purpose
`rpm.sh` is a packaging driver that builds binary RPMs for distcc from a pre-generated source tarball. It prepares temporary RPM source/build directories, validates host prerequisites, invokes `rpmbuild` with the project’s spec file, and collects the resulting RPM artifacts back into the working directory.

## Important APIs/Data Structures
- Positional inputs:
  - `$1` -> `PACKAGE`
  - `$2` -> `VERSION`
- Derived names:
  - `fullname="${PACKAGE}-${VERSION}"`
  - `archive=../$fullname.tar.gz`
  - `RPM_SOURCE_DIR="/tmp/rpmsource-$fullname"`
  - `RPM_BUILD_DIR="/tmp/rpmbuild-$fullname"`
- Key external tools/files:
  - `/usr/bin/rpmbuild`
  - `/usr/lib/rpm/find-requires`
  - `RedHat/rpm.spec`

## Control Flow
- The script first checks whether `/usr/bin/rpmbuild` exists and exits cleanly with a warning if RPM tooling is unavailable.
- It then probes `/proc/self/maps` and `/usr/lib/rpm/find-requires` for an old RPM/kernel incompatibility around the synthetic `linux-gate.so.1` dependency; on a bad combination it prints remediation guidance and exits with failure.
- It validates required arguments, verifies it is being run from the `packaging` directory under the project root, and ensures the source tarball from `make dist` exists.
- Temporary source and build directories under `/tmp` are created, with a `trap` registered to remove them on exit or signal.
- The source tarball is copied into the temporary source directory, and `rpmbuild -bb RedHat/rpm.spec` is executed with `NAME`, `VERSION`, `_sourcedir`, `_builddir`, and `_rpmdir` macros overridden for this run.
- After the build, any old RPMs matching the package/version pattern in the current directory are removed, new RPMs are moved back from the temporary RPM output tree, and the resulting files are listed.

## Dependencies
- Requires `/bin/sh -e`, `/proc/self/maps`, `grep`, `cat`, `cp`, `mkdir`, `mv`, `rm`, `ls`, and the RPM build toolchain.
- Depends on the parent project having already produced `../<package>-<version>.tar.gz` via `make dist`.
- Uses the packaging recipe in `sources/distcc/packaging/RedHat/rpm.spec`.

## Integration Points
- This is the direct driver for `rpm.spec`; its macro overrides allow the generic spec template to be reused across versions.
- Its outputs can feed `sources/distcc/packaging/deb.sh` for cross-format conversion or `googlecode_upload.py` for release publication.
- It encodes packaging policy assumptions about where distcc’s generated source archive lives relative to the `packaging` directory.

## Risks
- The script relies on legacy RPM internals, including `/usr/lib/rpm/find-requires`, and a historical kernel/RPM workaround that may no longer match modern distributions.
- Temporary directories live in `/tmp` with predictable names derived from package/version; concurrent runs for the same version could interfere with each other.
- Cleanup and artifact collection use broad filename globs, so running in a cluttered packaging directory may remove or move unintended matching RPMs.
- A missing `make dist` step is treated as a non-fatal usage-style exit (`0`) in several branches, which can hide failures in naive automation.

## Test/Build Signals
- A successful run ends by listing one or more `.rpm` files in the current packaging directory.
- Early warnings about missing `rpmbuild`, wrong working directory, missing tarball, or the `linux-gate` dependency issue provide actionable pre-build diagnostics.
- Because the script uses `set -e`, unexpected command failures during directory setup, copying, or `rpmbuild` execution abort the process immediately.
