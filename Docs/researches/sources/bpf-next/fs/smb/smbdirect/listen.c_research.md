# Research: sources/bpf-next/fs/smb/smbdirect/listen.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/listen.c`
- Purpose: server listen socket setup and RDMA `CONNECT_REQUEST` handling, including backlog enforcement and child socket creation.
- Important symbols/configuration: `smbdirect_socket_listen()`, `smbdirect_listen_rdma_event_handler()`, `smbdirect_listen_connect_request()`, placeholder `smbdirect_new_rdma_event_handler()`.
- Dependencies: RDMA listen/connect-request flow, device capability checks via `smbdirect_frwr_is_supported()`, child socket construction from `socket.c`, accept-side negotiation from `accept.c`.
- Integration role: receives new RDMA connection requests on a listening `smbdirect_socket`, validates transport type/policy, enqueues child sockets on the listener’s pending list, and starts server-side negotiation.
- Risks: backlog accounting is done from live `pending` and `ready` list lengths and may race under load; failure paths detach `new_id` ownership carefully, so misuse could leak or double-destroy child IDs.
- Study notes: `CONNECT_REQUEST` immediately switches `new_id->event_handler` away from the listener to avoid accidental reuse before a real child socket owns it.
