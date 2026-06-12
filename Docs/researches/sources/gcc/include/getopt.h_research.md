# Research: sources/gcc/include/getopt.h

## Purpose
This header declares the GNU `getopt` family and the global parser state variables used for option parsing. It serves as a portable declaration layer with care for conflicting system prototypes and mixed standards environments.

## Important APIs/data structures
Global parser state consists of `optarg`, `optind`, `opterr`, and `optopt`. Long-option descriptions use `struct option` with fields `name`, `has_arg`, `flag`, and `val`, plus `no_argument`, `required_argument`, and `optional_argument` constants. Declared functions are `getopt`, `getopt_long`, `getopt_long_only`, and the internal `_getopt_internal`. The declaration of `getopt` itself is conditional on `HAVE_DECL_GETOPT`, `__GNU_LIBRARY__`, and language mode to avoid prototype conflicts with other headers.

## Control flow
Option parsing is stateful across repeated calls: callers initialize by setting `optind` appropriately, then invoke `getopt` or a long-option variant repeatedly until `-1` is returned. The global variables communicate the discovered option argument, current scan position, error-suppression preference, and last unrecognized option.

## Dependencies
This header depends on feature-test/autoconf macros such as `HAVE_DECL_GETOPT`, on language-mode checks (`__STDC__`, `__cplusplus`), and on the selected C library. It deliberately avoids including `<unistd.h>` while accounting for the fact that other libraries may already declare `getopt`.

## Integration points
It is a standard CLI-parsing surface for utilities in the GNU ecosystem. The long-option structures and globals let higher-level code implement POSIX/GNU command-line behavior without directly depending on libc headers.

## Risks
The API is globally stateful, so it is not naturally reentrant or thread-friendly. Prototype emission is intentionally conservative; code that assumes a fully prototyped `getopt` in all environments may run into compile differences. `_getopt_internal` is explicitly marked internal-only, so external use would couple callers to implementation details.

## Test/build signals
The heavy conditional declaration logic is itself the main build signal. Validation should include compiling under C and C++, with and without prior libc declarations, and runtime parsing tests that cover short options, long options, optional arguments, error suppression, and `optind` reset behavior.
