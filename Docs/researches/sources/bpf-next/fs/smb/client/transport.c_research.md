# Research: sources/bpf-next/fs/smb/client/transport.c

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/client/transport.c`
- Purpose: implements core transport-side request sending, credit waiting/accounting, MID lifecycle management, synchronous/async send-receive paths, channel selection, and read-response data handling.
- Important symbols/configuration: MID helpers (`cifs_wake_up_task`, `__release_mid`, `delete_mid`, `cifs_sync_mid_result`); send path (`smb_send_kvec`, `smb_rqst_len`, `__smb_send_rqst`, `smb_send_rqst`); credit flow (`wait_for_free_credits`, `wait_for_compound_request`, `wait_for_free_request`); high-level APIs (`cifs_call_async`, `compound_send_recv`, `cifs_send_recv`); read path helpers (`cifs_discard_remaining_data`, `cifs_readv_receive`).
- Dependencies: heavy use of `TCP_Server_Info` ops table callbacks (`setup_request`, `setup_async_request`, `check_receive`, `get_credits`, `get_credits_field`, `init_transform_rq`, `handle_cancelled_mid`, `map_error`, `read_data_offset`, `read_data_length`, etc.), socket APIs, wait queues, spinlocks, mempool MID allocation, and optional RDMA/compression/encryption paths.
- Integration role: this is the execution backbone between higher-level SMB operations and the network stack. It enforces RFC1002 framing, serializes request signing/sending under `cifs_server_lock`, manages reconnect behavior on partial send, and turns protocol responses into buffers/callbacks/MID states for upper layers.
- Risks: concurrency is the dominant risk area: MID queue ownership, cancellation races, partial sends, reconnect-instance validation, and credit accounting all cross lock domains. The code explicitly tolerates some unlocked reads (`cifs_pick_channel` on `in_flight`) for performance. `cifs_wait_mtu_credits()` is currently a stub that always returns success and no credits consumed, so its real semantics must be implemented elsewhere or are intentionally bypassed in this subset.
- Study notes: follow the send path in order: reserve credits -> `setup_request`/MID creation -> `smb_send_rqst` -> wait -> `cifs_sync_mid_result` -> `check_receive`. For read I/O, `cifs_readv_receive()` is the main parser and shows how short/malformed responses are converted into `smb_eio_trace_*` diagnostics.
