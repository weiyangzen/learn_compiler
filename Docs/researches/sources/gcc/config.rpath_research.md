# Research: sources/gcc/config.rpath

## Purpose
`config.rpath` emits host-specific shell assignments describing how a build should encode shared-library runtime search paths. It is a configure helper derived from libtool logic.

## Important APIs/data structures
Important inputs are `host`, `CC`, `GCC`, `LDFLAGS`, `LD`, and `with_gnu_ld`. Key computed variables are `wl`, `libext`, `shrext`, `hardcode_libdir_flag_spec`, `hardcode_libdir_separator`, `hardcode_direct`, `hardcode_minus_L`, `libname_spec`, and the final `acl_cv_*` output assignments.

## Control flow
The script splits the host tuple into CPU, vendor, and OS. It first determines how to pass linker flags through the compiler driver via `wl`. It then decides whether the linker supports shared libraries and how hardcoded runtime paths work, with separate logic for GNU and non-GNU linkers. A second major case chooses shared-library suffixes and other dynamic-linker conventions. Finally it escapes shell-sensitive characters and prints normalized `acl_cv_*` variables on stdout for configure to capture.

## Dependencies
It depends on shell utilities, `sed`, and linker/compiler probing through `$LD --help`, `$LD -v`, or compiler-name heuristics.

## Integration points
Generated `configure` scripts source or execute this helper to populate cached runtime-path variables that later influence libtool-like link commands and shared-library installation behavior.

## Risks
The script encodes old linker folklore and many host-specific exceptions. Misdetecting `with_gnu_ld`, linker ELF support, or hardcoding behavior can produce broken runtime paths or incorrect shared-library suffixes.

## Test/build signals
A useful signal is whether configure captures sensible `acl_cv_wl`, `acl_cv_shlibext`, and `acl_cv_hardcode_*` values for the current host/linker pair. Downstream link lines and produced binaries should reflect those settings without runtime loader failures.
