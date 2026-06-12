# Research: sources/gcc/config/largefile.m4

## Purpose
`largefile.m4` wraps `AC_SYS_LARGEFILE` with GCC/binutils-specific Solaris policy so all in-tree directories agree on large-file support, plugin support, and GDB compatibility.

## Important APIs/Data Structures
The file exports one macro, `ACX_LARGEFILE`. It depends on canonical host/target names, invokes `AC_PLUGINS`, may set `enable_largefile`, may clear `plugins`, and can substitute `LARGEFILE_CPPFLAGS`.

## Control Flow
After canonicalization and plugin setup, the macro checks native 32-bit Solaris SPARC/x86 hosts. It compiles `<sys/procfs.h>` with `_FILE_OFFSET_BITS=64` and `_STRUCTURED_PROC` to see whether large-file support conflicts with procfs. If native GDB is in-tree and enabled, and the probe says procfs is incompatible, it defaults `enable_largefile=no` unless the user already overrode it; if plugins were enabled, it warns and disables them because plugin support requires large-file support. When large-file support is off, it explicitly substitutes `-U_FILE_OFFSET_BITS` to counter newer g++ defaults, then runs `AC_SYS_LARGEFILE`.

## Dependencies
This macro depends on `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_PLUGINS`, the Solaris procfs headers, source-tree layout near `../gdb`, and Autoconf’s `AC_SYS_LARGEFILE`.

## Integration Points
It coordinates ABI-related file-offset policy across GCC, binutils, and GDB subtrees so shared structures and plugin features remain consistent throughout the multi-directory build.

## Risks
The policy is intentionally tree-aware and not purely host-capability-based, so moving directories or changing adjacent configure options can alter behavior. Solaris-specific overrides also mean local user expectations around `--enable-largefile` can be surprising.

## Test/Build Signals
Signals include the Solaris procfs compile result, any warning that plugin support was disabled due to GDB incompatibility, and the final large-file preprocessor flags. Later ABI mismatches across directories are a sign this coordination failed.
