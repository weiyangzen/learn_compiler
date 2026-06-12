# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-antipatterns-1.c

## Purpose
This file is a catalog of analyzer infoleak anti-patterns adapted from a standalone kernel-style demo module. It intentionally mixes stack and heap cases, missing field initialization, padding leaks, unchecked copy failures, union partial writes, and a kernel-pointer exposure placeholder to characterize current analyzer strengths and gaps.

## Important APIs/Data Structures
`struct infoleak_buf`, `struct infoleak_2`, `struct infoleak_3`, `struct infoleak_4`, and `struct infoleak_5` each embody a different leak shape. `kmalloc`/`kfree` model heap allocation with GCC’s `malloc(kfree)` attribute, while `copy_from_user` and `copy_to_user` from `test-uaccess.h` are the modeled sources and sinks. `EFAULT` and `GFP_KERNEL` preserve Linux-style control flow.

## Control Flow
Each function isolates one pattern. `infoleak_stack_no_init` and `infoleak_heap_no_init` copy fully uninitialized objects. `*_missing_a_field` initialize only one field. `infoleak_stack_padding` and `infoleak_stack_union` expose padding or partially initialized union storage. `infoleak_stack_unchecked_err` shows that ignoring `copy_from_user` failure can forward uninitialized stack contents. `infoleak_stack_kernel_ptr` documents a leak class the analyzer does not yet report.

## Dependencies
The file depends on `test-uaccess.h` for modeled usercopy, on `../analyzer/analyzer-decls.h` for analyzer support, and on GCC GNU C plus kernel-style typedefs. Some expected warnings are marked `xfail`, documenting known heap-analysis limitations.

## Integration Points
This source acts as a broad regression inventory for analyzer behavior. It integrates via many `dg-warning`, `dg-message`, and `xfail` expectations rather than through a dedicated plugin. The heap cases also cross-check interaction between infoleak detection and the analyzer’s separate null-dereference and leak diagnostics.

## Risks
Because this is a mixed bag of expected successes and known failures, analyzer behavior changes can legitimately affect multiple directives at once. The heap cases are especially fragile: better heap modeling could flip `xfail` expectations, while worse path exploration could lose warnings entirely. The kernel-pointer case is explicitly a future-work placeholder.

## Test/Build Signals
The compile-only signal is a matrix of expected diagnostics. Stack-based cases should warn on exposures with byte-count notes; heap cases currently expect exposure warnings only under `xfail` while still emitting other warnings like possible null dereference and leaked allocation. No runtime behavior is checked.

