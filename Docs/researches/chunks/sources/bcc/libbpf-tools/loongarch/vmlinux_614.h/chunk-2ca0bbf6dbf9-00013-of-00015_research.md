## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

Purpose: this chunk is a generated kernel type-layout header slice, not hand-written logic. It exposes concrete struct layouts for a LoongArch Linux 6.14 kernel surface, covering tracepoint payloads plus core subsystem internals. The visible content is dominated by data definitions that BPF/libbpf-side code can use for typed field access.

Important symbols/configuration:
- Tracepoint payload structs: many `trace_event_raw_*` records such as `trace_event_raw_sys_enter`, `trace_event_raw_sys_exit`, `trace_event_raw_tcp_probe`, `trace_event_raw_xdp_*`, `trace_event_raw_xfs_*`, `trace_event_raw_xhci_*`, `trace_event_raw_xprt_*`. These model per-event binary payloads emitted by kernel tracing.
- Tracing infrastructure: `tracepoint`, `tracer`, `tracer_flags`, `trace_probe_event`, `trace_uprobe`, `trace_probe_log`, `trace_parser`, `trace_pid_list`, `trace_event_call`-adjacent state via embedded members.
- Major subsystem ABI/type surfaces:
  - TTY/UART: `tty_driver`, `tty_struct`, `tty_operations`, `tty_ldisc_ops`, `uart_8250_port`, `uart_ops`, `uart_driver`.
  - UDP/XDP/VXLAN: `udp_sock`, `udp_table`, `udp_tunnel_*`, `xdp_frame`, `xdp_sock`, `xdp_umem`, `vxlan_dev`, `vxlan_sock`, `vxlan_fdb`.
  - USB/XHCI: `urb`, `usb_device`, `usb_interface`, `usb_gadget`, `usb_hcd`, `usb_request`, many USB descriptor structs, plus `trace_event_raw_xhci_*`.
  - Virtio: `virtio_device`, `virtio_driver`, `virtqueue`, `vring*`, `virtio_blk*`, `virtio_pci_device`.
  - XFRM/IPsec: `xfrm_state`, `xfrm_policy`, `xfrm_type`, `xfrm_usersa_info`, related userspace ABI structs.
  - XFS: extensive on-disk, in-memory, and trace structs such as `xfs_sb`, `xfs_dinode`, `xfs_inode`, `xfs_btree_cur`, `xfs_buf`, `xfs_log_item`, `xfs_attr*`, `xfs_da*`, `xfs_bulkstat`, `xfs_trans_resv`.
- Layout-sensitive patterns: flexible arrays (`[0]`), packed structs (`__attribute__((packed))`), bitfields, endianness-tagged integers (`__be*`, `__le*`), and opaque forward declarations.

Dependencies:
- Relies on prior typedefs/enums/forward declarations elsewhere in the same header, e.g. `xfs_agnumber_t`, `dma_addr_t`, `enum usb_device_speed`, `enum xfs_group_type`, `struct trace_entry`.
- Encodes Linux internal subsystem types rather than standalone library interfaces.
- Consumers must compile with matching kernel-style integer and attribute definitions.

Integration role:
- This file serves as an ABI/type bridge between BPF/libbpf tooling and kernel memory/tracepoint layouts.
- The trace-event structs are especially relevant for BPF programs attaching to tracepoints/raw tracepoints.
- The broader subsystem structs enable selective field reads from kernel objects when probes inspect sockets, USB state, XFS metadata, workqueues, virtio rings, and similar internals.

Risks:
- Extremely version- and architecture-sensitive: offsets, padding, enum widths, and bitfields can drift across kernel releases/configs.
- The chunk mixes stable-ish UAPI-looking structs with highly unstable internal structs; treating them equally is dangerous.
- Flexible arrays and packed/on-disk structs are easy to misuse if code assumes fixed trailing storage or native alignment.
- Pointer-heavy structs here expose shape, not ownership/lifetime guarantees; dereference safety depends on probe context.
- XFS and tracing structs are particularly dense; many fields are only meaningful with subsystem-specific invariants not present in this chunk.

Study notes:
- Treat this as generated schema. Read by subsystem cluster, not top-to-bottom.
- For tracing work, start with `trace_event_raw_*` plus `tracepoint`/`tracer`.
- For networking probes, focus on `udp_*`, `xdp_*`, `vxlan_*`, `xfrm_*`.
- For storage/filesystem probes, the XFS block at the end is the highest-signal region in this chunk.
- Any code using these layouts should prefer minimal field access and revalidate against the exact target kernel/BTF.
