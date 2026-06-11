# Research: sources/bpf-next/fs/nfsd/nfs4callback.c

Source group: `group-003618-a80d5826ddd2`
Grouped report: `Docs/researches/groups/group-003618-a80d5826ddd2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4callback.c`
- **Purpose:** Implements the NFSv4 server-side callback client: XDR encode/decode for outbound callbacks, callback RPC procedure tables, backchannel client setup, and callback workqueue/task lifecycle.
- **Important symbols/configuration:** `struct nfs4_cb_compound_hdr` tracks callback compound framing; `nfs_cb_errtbl` translates NFS callback status to Linux errno; `nfs4_cb_procedures[]` maps logical callback ops to RPC procedures; `NFS4_CB_PROGRAM`/`NFS4_CB_VERSION` define the callback RPC program; `CONFIG_NFSD_PNFS` gates layout recall support.
- **Protocol/XDR surface:** Encoders/decoders cover `CB_NULL`, `CB_GETATTR`, `CB_RECALL`, `CB_RECALL_ANY`, `CB_LAYOUTRECALL`, `CB_NOTIFY_LOCK`, and `CB_OFFLOAD`. `decode_cb_sequence4res*()` handles NFSv4.1 backchannel `CB_SEQUENCE`, including target highest slot updates.
- **Dependencies:** Uses sunrpc client/XDR infrastructure (`rpc_clnt`, `rpc_task`, `xdr_stream`), NFSD state/session/client objects from `state.h`, per-net namespace state from `netns.h`, tracepoints from `trace.h`, and generated callback attribute decoders from `nfs4xdr_gen.h`.
- **Integration role:** This is the transport/control layer behind higher-level callback users. `nfs4layouts.c` uses it for `CB_LAYOUTRECALL`; copy offload code uses it for `CB_OFFLOAD`; delegation and lock code use recall/getattr/notify callbacks. `nfsd_net_cb_init()` installs the per-net RPC program consumed by `setup_callback_client()`.
- **Concurrency/lifecycle:** NFSv4.1 slot management is explicit (`grab_slot`, `nfsd41_cb_get_slot`, `nfsd41_cb_release_slot`), with per-session locking and per-client wait queues. Actual callback submission is serialized via `cl_callback_wq`; requeue and shutdown are coordinated with `NFSD4_CLIENT_CB_*` and `NFSD4_CALLBACK_*` bits plus `cl_cb_inflight`.
- **Risks:** Subtle retry behavior around `CB_SEQUENCE` errors, slot leakage on `BADSLOT`/`SEQ_MISORDERED`, manual XDR space reservation assumptions, and complex reference/ownership rules for callback credentials, transports, and referring-call lists. Several paths intentionally distinguish NFSv4.0 vs 4.1 behavior, so version mistakes would be high impact.
- **Study notes:** Start with `nfsd4_run_cb_work()`, `nfsd4_cb_prepare()`, `nfsd4_cb_done()`, and `setup_callback_client()` to understand execution flow, then read the per-op encoder/decoder pairs.
