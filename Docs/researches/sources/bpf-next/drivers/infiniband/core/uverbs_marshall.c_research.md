# Research: sources/bpf-next/drivers/infiniband/core/uverbs_marshall.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_marshall.c`
- Purpose: marshals kernel RDMA addressing/path/QP state structures into legacy userspace verb response structs.
- Important symbols: `rdma_ah_conv_opa_to_ib()` converts OPA AH attrs to IB-compatible form; `ib_copy_ah_attr_to_user()` and `ib_copy_qp_attr_to_user()` populate userspace-visible structs; `ib_copy_path_rec_to_user()` handles OPA-to-IB path record conversion.
- Dependencies/config: uses `rdma_ah_*` accessors, `ib_query_port()`, `OPA_MAKE_ID`, `sa_convert_path_opa_to_ib()`, and old UAPI structs from `rdma/ib_marshall.h`.
- Integration role: compatibility layer for legacy write-path commands and/or older userspace ABI structs that expect IB-format fields even when the device/path is OPA.
- Risks: conversion behavior is lossy by design; on query-port failure OPA AH conversion falls back to a default subnet prefix and returns `-EINVAL`; userspace struct layout assumptions are ABI-sensitive.
- Study notes: this file is mostly pure data translation; useful when tracing how kernel-native `rdma_ah_attr` / `sa_path_rec` become stable userspace binary layouts.
