## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (chunk)

- **Purpose**: This chunk is a large slice of an auto-generated kernel type header for PowerPC. It preserves C struct layouts, unions, bitfields, and callback signatures that libbpf/BPF-side code can use for CO-RE-style field access and ABI-aware introspection. The visible range is layout-heavy rather than algorithmic.

- **Important symbols / configuration surfaces**: The chunk spans many kernel subsystems:
  - Routing and packet path types: `fib6_*`, `fib_*`, `flowi{4,6}`, `flow_action*`, `flow_dissector_key_*`, `inet_frag_queue`, `ip_tunnel*`, `ip6_tnl`, multicast/address structs like `ifmcaddr6`, `inet6_ifaddr`, `in_ifaddr`.
  - VFS / file APIs: `file_operations`, `inode_operations`, `fs_context`, `fs_parameter*`, `iomap*`, `file_lock*`, `file_system_type`.
  - Tracing / perf: `trace_iterator`, `ftrace_*`, `pmu`, `imc_pmu`, `hw_perf_event`, `hwlat_entry`.
  - Async I/O: a very large `io_uring` surface including `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_uring_cqe`, buffer/resource registration structs, timeout/poll/wq helpers.
  - RDMA/InfiniBand: `ib_device_ops`, `ib_device`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_flow_*`, `ib_port_*`.
  - IOMMU and virtualization/powerpc platform types: `iommu_*`, `iopf_*`, `hv_*`, `hvc_*`, `hvsi_*`, `fw_dump`, PowerPC option vectors, `iommu_table*`.
  - Device/input/HID/I2C areas: `hid_*`, `input_*`, `i2c_*`.
  - Storage/driver ABI structs: `ipr_*` controller/queue/dump structs.

- **Dependencies**: Nearly every type depends on core kernel primitives already declared elsewhere in the header: `list_head`, `hlist_*`, `rb_node/root`, `xarray`, `spinlock_t`, `mutex`, `refcount_t`, `callback_head`, `work_struct`, `timer_list`, `net_device`, `sock`, `sk_buff`, `file`, `inode`, `device`, `module`. This file is acting as a flattened dependency graph of kernel BTF-visible types.

- **Integration role**: For `bcc/libbpf-tools`, these definitions are the architecture-specific contract between userspace BPF programs and the running kernel’s data layouts. Tools that inspect sockets, routes, files, perf events, io_uring state, or device/kernel tracing data can only safely read fields when these layouts match the target kernel ABI closely enough.

- **Risks**:
  - Layout sensitivity is extreme: flexible arrays (`[0]`), packed structs, anonymous unions, and bitfields (`u8 ...:1`, mixed-endian fields) are everywhere.
  - This chunk is architecture- and kernel-version-coupled; stale headers can silently misread kernel memory.
  - Many structs embed function pointers and opaque subsystem-private pointers; useful for type identity, but dangerous if consumers assume semantics from layout alone.
  - Partial-view caveat: this chunk begins mid-struct and ends mid-struct (`ipr_ioa_cfg`), so some surrounding context and complete type ownership rules are not visible here.

- **Study notes**:
  - Treat this file as a schema, not implementation.
  - The most relevant clusters for BPF tooling are usually networking (`fib*`, `flow*`, `inet*`), tracing/perf (`ftrace_*`, `pmu`, `hw_perf_event`), and async I/O (`io_ring_ctx`, `io_kiocb`, `io_uring_sqe/cqe`).
  - When reading any field, check for embedded unions/bitfields first; many “same” structs encode multiple subsystem modes in one layout.
  - PowerPC-specific runtime surfaces are visible in `hv_*`, `hvc_*`, option-vector, and IOMMU table structures, which matter for architecture-specific tooling and crash/debug environments.
