# Research: sources/bpf-next/include/rdma/uverbs_ioctl.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/uverbs_ioctl.h`
- Purpose: the main DSL and parsing interface for the modern RDMA userspace ioctl API, including attribute schemas, compressed API keys, parser result storage, and copy/get helpers.
- Important symbols: `struct uverbs_attr_spec`, `struct uverbs_attr_def`, `struct uverbs_method_def`, `struct uverbs_object_def`, and `struct uapi_definition`; key-building helpers like `uapi_key_obj()`, `uapi_key_ioctl_method()`, and `uapi_key_attr()` compress object/method/attr tuples into radix-tree keys.
- Dependencies/integration: sits on top of `uverbs_types.h`, `rdma_user_ioctl.h`, UAPI command headers, `ib_device_ops`, userspace copy helpers, and optional `CONFIG_INFINIBAND_USER_ACCESS`; many macros (`UVERBS_ATTR_*`, `DECLARE_UVERBS_*`, `UAPI_DEF_*`) are compile-time schema generators.
- Risks: attr ID ranges and namespace bits are tightly encoded; wrong IDs silently become `UVERBS_API_KEY_ERR`. Pointer attributes have nuanced size/zero-extension rules, and `copy_from_user` helpers assume prior validation. Many helpers degrade to `-EINVAL` when user-access support is off.
- Study notes: understand the three layers separately: schema declaration macros, radix-key encoding, and parsed attribute access (`uverbs_attr_get*`, `uverbs_copy_from*`, `uverbs_get_const*`). This header is central to how verbs methods are described.
