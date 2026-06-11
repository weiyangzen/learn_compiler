## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

- Purpose: this chunk is a generated kernel-layout header fragment for LoongArch. It captures BTF-relevant type layouts and function-pointer signatures rather than executable logic. The visible slice is dominated by XFS internals, xHCI USB controller structs, AF_XDP/XDP and `xtables` networking structs, compression/memory-pool structs, and a very large set of BPF/helper/tracepoint typedefs.

- Important symbols and configuration:
  - XFS state and log plumbing: `struct xfs_mount`, `xfs_perag`, `xfs_quotainfo`, `xfs_trans`, `xlog`, `xlog_in_core`, `xlog_ticket`, `xfs_refcount_intent`, `xfs_rmap_intent`, `xfs_rtgroup`.
  - xHCI device/controller ABI layouts: `struct xhci_hcd`, `xhci_ring`, `xhci_segment`, `xhci_interrupter`, `xhci_port`, `xhci_container_ctx`, `union xhci_trb`.
  - AF_XDP/XDP data path types: `xsk_buff_pool`, `xsk_queue`, `xsk_map`, `xsk_dma_map`, `xsk_tx_metadata`.
  - Netfilter extension ABI: `xt_match`, `xt_target`, `xt_table`, `xt_table_info`, `xt_action_param`, `xt_tcp`, `xt_udp`.
  - Compression / memory / storage support types: `xz_dec*`, `zpool*`, `zs_pool`, `zspage`, `zswap_pool`, `zstd_ctx`.
  - BPF/BTF signatures: `bpf_func_t`, `bpf_prog_run_fn`, many `btf_bpf_*` helper typedefs, and many `btf_trace_*` tracepoint callback typedefs.

- Dependencies visible in the chunk:
  - Heavy reliance on kernel core types and forward declarations such as `struct workqueue_struct`, `struct xarray`, `struct list_head`, `struct dentry`, `struct usb_hcd`, `struct sk_buff`, `struct bpf_map`, `struct sock`, `struct inode`, `struct seq_file`.
  - Uses kernel integer/endian types like `__le32`, `__be64`, `u64`, `atomic_t`, `spinlock_t`, `uuid_t`.
  - Flexible/zero-length array patterns appear repeatedly, e.g. `...[0]`, which matter for layout-sensitive tooling.

- Integration role:
  - This header exists to let libbpf/BCC tooling compile architecture- and kernel-specific probes against exact kernel layouts and callable signatures.
  - The XFS and xHCI structs are especially relevant for deep tracing of filesystem and USB internals; the `btf_bpf_*` and `btf_trace_*` typedefs map helper and tracepoint calling conventions into C.

- Risks:
  - Extremely version-sensitive: these are internal kernel layouts, not stable UAPI.
  - Bitfields, packed structs, flexible arrays, and embedded locks/counters make offset assumptions fragile.
  - Helper/trace typedef presence does not guarantee the target kernel actually exposes or permits them at runtime.
  - Because this is only a chunk, relationships to macros, enums, and companion definitions elsewhere in the file are incomplete.

- Study notes:
  - Treat this file as ABI metadata, not behavior documentation.
  - The chunk is organized by subsystem families; that is the fastest way to navigate it.
  - For BPF research, prioritize stable helper signatures and only read deep struct fields when the probe truly needs kernel-private state.
  - The XFS naming patterns are useful landmarks: intent/done pairs (`rui`/`rud`, `xmi`/`xmd`), mount/per-AG/log layers, and trace typedef families prefixed with `btf_trace_xfs_...`.
