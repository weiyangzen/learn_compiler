# Research: sources/bpf-next/drivers/infiniband/core/rdma_core.h

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/rdma_core.h`
Purpose: public internal header for the uverbs core object/runtime API and for the runtime description of the uverbs syscall surface.

- Important symbols: lifecycle APIs `uverbs_destroy_ufile_hw()`, `uobj_destroy()`, `uverbs_get_uobject_from_file()`, `uverbs_finalize_object()`, `setup_ufile_idr_uobject()`, `release_ufile_idr_uobject()`. Runtime schema types: `struct uverbs_api_ioctl_method`, `struct uverbs_api_write_method`, `struct uverbs_api_attr`, `struct uverbs_api`.
- Configuration/runtime schema: `uverbs_api` stores a radix tree of API objects plus legacy write-method tables; inline helpers `uapi_get_object()` and `uapi_get_method()` resolve object IDs and command IDs with defined error conventions such as `-ENOMSG` for “any object”.
- Dependencies: `rdma/uverbs_types.h`, `rdma/uverbs_ioctl.h`, `rdma/ib_verbs.h`, and kernel radix tree infrastructure.
- Integration role: shared contract between uverbs method dispatch code and `rdma_core.c`; also declares external uAPI definition arrays for different object families (`cq`, `qp`, `mr`, `wq`, etc.).
- Risks: object lookup and command decoding are ABI-sensitive; callers must honor the documented finalize step or leak/leave objects locked.
- Study notes: this header is the concise map of the uverbs object framework; most behavior is implemented in `rdma_core.c`.
