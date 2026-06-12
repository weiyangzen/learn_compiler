# Research: sources/gcc/include/vtv-change-permission.h

## Purpose
This header declares the permission-toggle hook used by GCC's VTV machinery and publishes the page-size constant that surrounding code should use when managing those permissions.

## Important APIs/Data Structures
The public interface is `__VLTChangePermission(int)`, with argument values `__VLTP_READ_ONLY` and `__VLTP_READ_WRITE`. `VTV_PAGE_SIZE` is selected at compile time from a small platform-specific matrix: a `BIG_PAGE_SIZE` override, Solaris/SPARC 8192-byte pages, LoongArch LP64 16384-byte pages, and 4096 otherwise.

## Control Flow
There is no executable logic beyond preprocessor selection. Client code chooses a permission mode constant and calls `__VLTChangePermission`, presumably before and after mutating protected VTV state. The page-size macro provides the alignment/granularity assumptions those permission changes should use.

## Dependencies
The header depends only on compile-time target macros and C/C++ linkage handling.

## Integration Points
This is an ABI surface between GCC-generated or GCC-runtime VTV code and the low-level implementation that actually changes memory protections. The page-size macro ties it to virtual-memory management and target page granularity.

## Risks
The file itself flags one portability gap: `BIG_PAGE_SIZE` currently falls back to a placeholder `4096`. The LoongArch branch also documents that only the default 16 KiB kernel page size is supported. Permission-changing code is inherently platform-sensitive, so wrong page-size assumptions can lead to faults or silently ineffective protection changes.

## Test/Build Signals
The compile-time target branches are the main build signals. Tests should validate that the right `VTV_PAGE_SIZE` is selected per target configuration and that transitions between read-only and read-write modes are paired correctly by callers.
