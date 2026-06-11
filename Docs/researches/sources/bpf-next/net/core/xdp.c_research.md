# Research: sources/bpf-next/net/core/xdp.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/core/xdp.c`
- Purpose: core XDP runtime support for RX queue registration, XDP memory-model registration, frame/buffer return paths, XDP-to-SKB conversion, metadata kfunc registration, and per-device XDP feature flag updates.
- Important symbols:
  - RXQ lifecycle: `__xdp_rxq_info_reg()`, `xdp_rxq_info_unreg()`, `xdp_rxq_info_reg_mem_model()`, `xdp_rxq_info_attach_page_pool()`.
  - Memory registry: global `mem_id_pool`, `mem_id_ht`, `__xdp_reg_mem_model()`, `xdp_reg_mem_model()`, `xdp_unreg_mem_model()`, `mem_allocator_disconnect()`.
  - Return/conversion paths: `__xdp_return()`, `xdp_return_frame*()`, `xdp_return_buff()`, `xdp_build_skb_from_buff()`, `xdp_build_skb_from_zc()`, `__xdp_build_skb_from_frame()`, `xdp_convert_zc_to_xdp_frame()`.
  - BPF ABI hooks: `bpf_xdp_metadata_rx_*()` kfunc stubs, `xdp_metadata_kfunc_set`, `bpf_dev_bound_kfunc_id()`.
  - Feature flags: `xdp_set_features_flag*()`, redirect-target helpers.
- Dependencies/configuration: relies on `page_pool`, `xsk` buffer pool support, `rhashtable`, `ida`, RCU, BTF kfunc registration, NAPI/page-pool helpers, and `CONFIG_PAGE_POOL` for some zero-copy SKB conversion paths.
- Integration role: sits between NIC drivers, XDP BPF programs, page-pool/XSK allocators, and the normal SKB stack. It also exposes many GPL symbols used by drivers and other net/core components.
- Risks/study notes:
  - Memory-ID lifecycle is concurrency-heavy: lazy hash-table init, cyclic ID reuse, RCU-delayed free, and page-pool callback-driven disconnect all interact.
  - `xdp_unreg_mem_model()` does a direct lookup and `page_pool_destroy()` for `MEM_TYPE_PAGE_POOL`; correctness depends on the registry remaining consistent.
  - Metadata kfunc bodies here are default `-EOPNOTSUPP` stubs; the visible role is ABI registration and device-bound identification, not implementation.
  - Frame-return code distinguishes page-pool/shared/order0/XSK ownership precisely; this file is central for understanding XDP buffer ownership rules.
