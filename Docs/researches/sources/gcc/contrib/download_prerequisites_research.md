# Research: sources/gcc/contrib/download_prerequisites

## Purpose
`download_prerequisites` downloads, verifies, extracts, and symlinks third-party prerequisite libraries used by GCC, such as GMP, MPFR, MPC, ISL, and gettext. It is intended to be run from the top level of a GCC source tree so the build can pick up in-tree symlinked dependencies.

## Important APIs/Data Structures
The package inventory is encoded in shell variables (`gmp`, `mpfr`, `mpc`, `isl`, `gettext`) and enumerated by `echo_archives()`. Operational flags include `graphite`, `verify`, `force`, `only_gettext`, `directory`, and `chksum_extension`. Helper functions include `die()` for fatal exits and `md5_check()` to emulate `md5sum --check` on macOS.

## Control Flow
The script handles `--help`/`--version`, parses long options in two passes, chooses a checksum tool based on OS and hash type, verifies it is run from a GCC top-level directory by checking `./gcc/BASE-VER`, and downloads missing archives with `wget` or `curl -LO`. If verification is enabled, it checks hashes against `contrib/prerequisites.{sha512,md5}`, then extracts each archive and creates symlinks like `gmp -> <directory>/gmp-.../`.

## Dependencies
It depends on shell tools such as `uname`, `grep`, `tar`, `gzip`, `bzip2`, `ln`, and either `wget` or `curl`. Integrity verification additionally requires one of `sha512sum`, `shasum`, `sha512`, `md5sum`, or `md5`, depending on the platform.

## Integration Points
This script is part of GCC bootstrap preparation. Build systems and developers use it to stage prerequisite source trees directly under the GCC source root without manually downloading and unpacking each package.

## Risks
It mutates the source-tree layout by extracting archives and creating symlinks, so running it in the wrong directory is harmful; the `BASE-VER` check mitigates that. Package versions and checksum files must stay synchronized, as the maintainer note states. Download and verification logic is OS-sensitive and depends on the presence and exact behavior of platform checksum tools.

## Test/Build Signals
Successful completion prints `All prerequisites downloaded successfully.` and leaves extracted directories plus top-level symlinks in place. Verification failures, missing checksum files, wrong working directory, or extraction errors are all fatal and serve as immediate build-prep signals.
