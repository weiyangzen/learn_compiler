# Research: sources/bpf-next/include/rdma/uverbs_named_ioctl.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/uverbs_named_ioctl.h`
- Purpose: convenience macro layer for defining named uverbs ioctl methods/objects with per-module symbol names.
- Important symbols: `UVERBS_METHOD`, `UVERBS_HANDLER`, `UVERBS_OBJECT` symbol builders; declaration helpers such as `DECLARE_UVERBS_NAMED_METHOD`, `DECLARE_UVERBS_NAMED_METHOD_DESTROY`, `DECLARE_UVERBS_NAMED_OBJECT`, and `ADD_UVERBS_ATTRIBUTES_SIMPLE`.
- Dependencies/integration: thin wrapper over `uverbs_ioctl.h`; requires `UVERBS_MODULE_NAME` to be defined before inclusion so symbols remain collision-free.
- Risks: this is heavy macro metaprogramming; symbol naming depends on include-time context and `__LINE__`, so debugging generated declarations can be awkward.
- Study notes: useful when reading driver code that registers named method tables; the actual ABI semantics still come from `uverbs_ioctl.h`.
