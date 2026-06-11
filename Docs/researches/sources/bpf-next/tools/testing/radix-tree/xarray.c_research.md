# Research: sources/bpf-next/tools/testing/radix-tree/xarray.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/xarray.c`
Purpose: userspace wrapper that pulls in the kernel `test_xarray.c` suite and provides a small standalone `main()`. Important symbols are `xarray_tests()`, the `#include "../../../lib/test_xarray.c"` inclusion model, and weak `main()`. Integration role: bridges kernel-side xarray tests into this userspace harness after `radix_tree_init()`/RCU setup; risk is extremely tight build-time coupling to the included kernel source and the surrounding shim headers. Study note: the final `nr_allocated` check is a leak detector for the shared radix-tree allocator shim.
