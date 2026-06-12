# Research: sources/gcc/config/mmap.m4

## Purpose
`mmap.m4` determines which memory-mapping strategies are safe on the host so GCC can use `mmap` aggressively without tripping known platform failures.

## Important APIs/Data Structures
The macro `GCC_AC_FUNC_MMAP_BLACKLIST` probes for `<sys/mman.h>`, `mmap`, and then caches behavior-specific results for plain-file mappings, `/dev/zero`, and anonymous mappings. It defines `HAVE_MMAP_FILE`, `HAVE_MMAP_DEV_ZERO`, and `HAVE_MMAP_ANON` selectively.

## Control Flow
The macro first checks for the header and function. If present, it runs a sequence of runtime and compile tests: read-only mapping of a normal file, mapping from `/dev/zero`, compile-time detection of `MAP_ANON` or `MAP_ANONYMOUS`, and finally runtime validation of anonymous mapping. Each successful route emits the matching define.

## Dependencies
This file depends on operating-system memory-mapping behavior, so it uses both compile and runtime probes. Cross-compilation reduces coverage because the strongest checks are `AC_TRY_RUN` based.

## Integration Points
Consumers can enable different I/O or caching strategies based on the emitted `HAVE_MMAP_*` defines, picking the safest available mapping mode on each host.

## Risks
Runtime mmap behavior is notoriously platform-specific, so cached results from one kernel or sandbox may not generalize. The macro also encodes legacy fallback paths like `/dev/zero` that are absent or restricted on some modern systems.

## Test/Build Signals
Configure prints separate checks for file-backed, `/dev/zero`, and anonymous mappings. The strongest positive signal is the presence of one or more `HAVE_MMAP_*` defines rather than mere `mmap` symbol availability.
