# Research: sources/bpf-next/drivers/infiniband/core/uverbs_uapi.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_uapi.c`
- Purpose: builds, finalizes, disables, and tears down the per-device uverbs API radix tree that both legacy write and modern ioctl paths consult.
- Important symbols: `uapi_add_elm()` / `uapi_add_get_elm()` manage radix insert-or-lookup; `uapi_merge_def()` recursively consumes `uapi_definition` chains; `uapi_merge_obj_tree()` and `uapi_merge_method()` instantiate object/method/attr nodes; `uapi_finalize_ioctl_method()` computes mandatory bitmaps, `destroy_bkey`, `has_udata`, and bundle sizing; `uapi_finalize_disable()` prunes unsupported objects/methods based on device ops and object dependencies; `uverbs_alloc_api()` assembles core plus driver definitions.
- Dependencies/config: depends on key encoding from `rdma_user_ioctl.h`, radix trees, RCU/SRCU, and the standard object definition arrays such as `uverbs_def_obj_*` from the other files.
- Integration role: this is the metadata compiler for the whole subsystem. It turns macro-declared object trees into a searchable runtime parse tree used by `ib_uverbs_write()` and `ib_uverbs_ioctl()`.
- Risks: correctness hinges on key encoding invariants, single NEW/DESTROY object assumptions per ioctl method, and precise disable/prune logic. Driver-provided enum attr definitions can point into module rodata, which is why disassociation explicitly NULLs those pointers.
- Study notes: this file explains the architecture. Read it to understand why standard-type files are mostly macro declarations plus a few handlers: the real “parser” is generated here at runtime from those definitions.
