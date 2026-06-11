# Research: sources/bpf-next/drivers/infiniband/core/uverbs_ioctl.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_ioctl.c`
- Purpose: ioctl-side marshalling/runtime for modern `RDMA_VERBS_IOCTL`; parses user attrs into a `uverbs_attr_bundle`, resolves object handles/FDs, invokes the selected ioctl method, and finalizes or aborts per-call resources.
- Important symbols: `struct bundle_priv` is the per-call working set; `_uverbs_alloc()` is the syscall-lifetime allocator; `uapi_compute_bundle_size()` precomputes stack vs heap bundle storage; `ib_uverbs_ioctl()` validates the ioctl header and enters SRCU; `ib_uverbs_run_method()` performs attr parsing, mandatory-bit checks, handler dispatch, and destroy-object special handling.
- Dependencies/config: relies on radix-tree encoded UAPI metadata from `uverbs_uapi.c`, `rdma_user_ioctl.h` key encoding, `srcu_dereference()` against `device->disassociate_srcu`, and many helper paths in `rdma_core.h`/`uverbs.h` such as `uverbs_get_uobject_from_file()`, `uverbs_finalize_object()`, and `uobj_destroy()`.
- Integration role: this is the generic executor for all named ioctl methods declared in the standard-type files; it bridges kernel UAPI descriptions to concrete driver callbacks and core object lifecycle.
- Risks: ABI compatibility is intentionally strict on trailing nonzero bytes (`zero_trailing`); duplicate attrs, unsupported mandatory attrs, size mismatches, and reserved-bit misuse all hard-fail; cleanup correctness depends on bitmap bookkeeping (`uobj_finalize`, `spec_finalize`, `uobj_hw_obj_valid`) and is easy to break if new attr/object kinds are added.
- Study notes: pay attention to `UVERBS_ATTR_TYPE_IDRS_ARRAY`, `destroy_bkey` handling, and `uverbs_fill_udata()`/`uverbs_copy_to*()` helpers, since many standard object handlers rely on these semantics rather than touching user memory directly.
