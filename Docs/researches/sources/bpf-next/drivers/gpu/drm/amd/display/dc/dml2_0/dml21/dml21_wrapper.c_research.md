# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.c

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper.c`
- Non-FPU wrapper lifecycle code for DML2.1 context creation, destruction, and deep-copying.
- Core behavior:
  - `dml21_allocate_memory` allocates `dml2_context`, embedded `dml2_instance`, and `dml2_display_cfg_programming`, then wires internal pointers.
  - `dml21_create` allocates and calls `dml21_init`.
  - `dml21_copy` preserves destination-owned allocations, memcpy-copies the context and internal blobs, restores pointers, then reinitializes the copied DML instance to repair internal references.
- Dependencies are the DML2.1 wrapper FPU init path plus kernel allocation APIs wrapped by `DC_RUN_WITH_PREEMPTION_ENABLED`.
- Integration role: this is the ownership layer around the heavier FPU-mode validation/programming implementation.
- Risks:
  - Allocation failure paths do not unwind earlier successful allocations, so partial-create leaks are visible.
  - `dml21_destroy` frees inner allocations but not the outer `dml2_context`; caller ownership must be exact.
  - Copy correctness depends on `dml2_initialize_instance` fully rebuilding all internal self-references after raw `memcpy`.
- Study note: this file shows that `dml2_context` is not trivially copyable despite being copied with `memcpy`; the explicit pointer repair is essential.
