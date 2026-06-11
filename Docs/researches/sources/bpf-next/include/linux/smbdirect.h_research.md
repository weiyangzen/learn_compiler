# Research: sources/bpf-next/include/linux/smbdirect.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/smbdirect.h`
- **Purpose:** Kernel interface for SMB Direct (SMB over RDMA) sockets, negotiation parameters, send batching, RDMA send/recv, and MR registration.
- **Important symbols/configuration:** `struct smbdirect_buffer_descriptor_v1`, `struct smbdirect_socket_parameters`, flag bits `SMBDIRECT_FLAG_PORT_RANGE_ONLY_IB/IW`, logging classes (`SMBDIRECT_LOG_*`), creation/setup APIs (`smbdirect_socket_create_*`, `smbdirect_socket_set_initial_parameters()`, `smbdirect_socket_set_kernel_settings()`), connection lifecycle (`bind/listen/accept/connect/shutdown/release`), send batching (`smbdirect_send_batch_storage`, `smbdirect_init_send_batch_storage()`), data send/recv APIs, and MR registration helpers.
- **Dependencies:** RDMA core (`rdma_cm_id`, `ib_device_attr`, `ib_poll_context`, `rdma/rw.h`), networking (`struct net`, `struct net_device`), iterators, `seq_file`, and socket accept plumbing.
- **Integration role:** Exposes a transport-layer API for higher SMB code to negotiate RDMA parameters once, then use stable send/recv/RDMA-read-write operations and MR lifetime management.
- **Risks:** This is protocol- and transport-sensitive. Parameter fields are packed and negotiated constants; changing semantics breaks interoperability. There is an explicit temporary send-batch compatibility shim. MR invalidation and remote-key handling need careful coordination with callers.
- **Study notes:** Start with `smbdirect_socket_parameters`, then follow the lifecycle: create -> set parameters -> connect/listen -> send/recv -> RDMA MR registration -> teardown. The logging callback surface is useful for tracing transport behavior.
