# Research: sources/bpf-next/net/vmw_vsock/hyperv_transport.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/hyperv_transport.c`
- Purpose: Hyper-V guest-to-host AF_VSOCK transport built on VMBus “Hyper-V Sockets”.
- Important symbols/configuration:
  - Transport-private state is `struct hvsock`, stored in `vsk->trans`.
  - Fixed/default ring sizing constants and MTU: `RINGBUFFER_HVS_*`, `HVS_MTU_SIZE`, `HVS_CLOSE_TIMEOUT`.
  - Service-ID mapping embeds the vsock port into a GUID shaped like `srv_id_template`.
  - `hvs_transport` implements only stream callbacks; datagram methods all return `-EOPNOTSUPP`.
- Dependencies:
  - Heavily tied to Hyper-V/VMBus APIs: channel open/close, packet iterators, connect requests, suspend/resume callbacks.
  - Registers into core as `VSOCK_TRANSPORT_F_G2H`; stream allowance only accepts `VMADDR_CID_HOST` and only in global namespace mode.
- Integration role:
  - Handles active connects from guest to host and passive connections offered by host-side Hyper-V Sockets, translating them into AF_VSOCK state transitions.
  - Uses core helpers like `vsock_find_bound_socket()`, `vsock_create_connected()`, `vsock_assign_transport()`, `vsock_insert_connected()`, and accept queue helpers.
- Risks:
  - Receive path state (`recv_desc`, partial payload offsets) is packet-iterator sensitive; malformed descriptors become `-EIO`.
  - Graceful close is timeout-driven; `close_work_scheduled` and extra socket refs must stay balanced.
  - Local CID is reported as `VMADDR_CID_ANY`, reflecting Hyper-V’s model rather than a stable guest CID, which is easy to misread.
- Study notes:
  - This backend is byte-stream only and simpler than virtio/VMCI in protocol surface, but tightly coupled to VMBus mechanics.
  - Connection establishment differs by direction: host-initiated offers attach to listening sockets; guest-initiated connects use GUID synthesis plus `vmbus_send_tl_connect_request()`.
