# Research: sources/bpf-next/tools/testing/selftests/bpf/xsk.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xsk.c`
Purpose: user-space AF_XDP helper library implementing UMEM creation, socket/ring setup, shared-UMEM contexts, netlink MTU changes, and thin helpers for XDP attach and XSKMAP management. Important symbols are `struct xsk_umem`, `struct xsk_ctx`, `struct xsk_socket`, mmap-offset discovery, ring mmap/setup, shared-context refcounting, and netlink helpers lifted from libbpf. Integration role: foundational support library reused by AF_XDP selftests and tools such as `xdp_hw_metadata`. Risks/study notes: lifecycle is subtle because UMEM fd reuse, ring mmap ownership, and `refcount`/`fill_save`/`comp_save` determine who unmaps/closes what.
