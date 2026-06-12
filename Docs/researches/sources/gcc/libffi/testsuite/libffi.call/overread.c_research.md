# Research: sources/gcc/libffi/testsuite/libffi.call/overread.c

## Purpose
Memory-safety regression that checks whether `ffi_call` reads past the end of argument objects. It uses page protections to turn overreads into immediate faults.

## Important APIs/Data Structures
- Linux-only test body guarded by `#ifdef __linux__`.
- Target `fn(unsigned char, unsigned short, unsigned int, unsigned long) -> int`.
- Uses `mmap`, `mprotect`, and page-size calculations to place argument objects at page boundaries.

## Control Flow
- Prepares a four-argument CIF for small integer widths.
- Maps three pages, marks the first and third as `PROT_NONE`, and places each argument pointer so the valid bytes end exactly at the protected-page boundary.
- Calls `ffi_call` once with edge-aligned objects and once with all pointers to the middle page base, expecting both calls to return zero without faulting.

## Dependencies
- `ffitest.h`.
- Linux virtual-memory APIs `<sys/mman.h>` and `<unistd.h>`.

## Integration Points
- Focuses on argument loading behavior rather than semantic arithmetic.
- Relevant to sanitizer-style safety guarantees for callers that provide tightly bounded buffers.

## Risks
- No coverage on non-Linux platforms because the whole test body is compiled away there.
- A failing implementation may crash rather than trip a tidy assertion.

## Test/Build Signals
- Success is silent; the main signal is absence of a segfault plus `CHECK((int)rint == 0)`.
- The source comment names PR 887, identifying it as bug-driven safety coverage.
