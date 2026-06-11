# Research: sources/bpf-next/fs/smb/client/smb2pdu.c

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smb2pdu.c`
- Purpose: main SMB2/SMB3 client PDU builder/decoder for CIFS. The visible code covers negotiate, session setup/logoff, tree connect/disconnect, create/open/close, ioctl, query/set info, directory enumeration, notify, locking, echo/flush, reconnect, and async/sync read/write paths.
- Important symbols/configuration:
  - `smb2_req_struct_sizes[]` is the fixed request `StructureSize` table indexed by SMB2 command.
  - `smb3_encryption_required()` centralizes seal/encryption policy using session flags, share flags, `tcon->seal`, and `global_secflags`.
  - `smb2_hdr_assemble()` stamps common header fields, credits, `TreeId`, `SessionId`, channel sequence, and signing bit.
  - Reconnect/channel management is concentrated in `smb2_reconnect()`, `cifs_chan_skip_or_disable()`, and `smb3_update_ses_channels()`.
  - Negotiation context helpers (`build_*_ctxt`, `assemble_neg_contexts`, `smb311_decode_neg_context`) implement SMB3.1.1 preauth, encryption, compression, signing, netname, and POSIX negotiate contexts.
  - Open/create context helpers (`add_lease_context`, durable handle builders, POSIX/SD/query-id/timewarp contexts) assemble SMB2 CREATE context chains.
  - Async I/O paths `smb2_async_readv()` / `smb2_async_writev()` integrate credits, replay, signing verification, netfs subrequests, and optional RDMA offload under `CONFIG_CIFS_SMB_DIRECT`.
- Dependencies:
  - Heavy reliance on CIFS core types and helpers from `cifsglob.h`, `cifsproto.h`, `smb2proto.h`, `smbdirect.h`, `compress.h`, `cached_dir.h`, and tracepoints from `trace.h`.
  - Uses `server->ops`/`server->vals` dispatch tables for dialect-specific behavior, lease parsing, interface queries, and session key generation.
  - Uses kernel crypto/random/NLS/path helpers and netfs tracing/accounting.
- Integration role: this is the execution layer that higher CIFS/VFS code calls to perform on-the-wire SMB2/SMB3 operations. It also bridges transport concerns upward by deciding when to sign, encrypt, replay, reconnect, or use SMBDirect.
- Risks:
  - Many manual offset/length/alignment calculations (`NameOffset`, create contexts, ioctl/query buffers, negotiate contexts) are correctness-sensitive.
  - Reconnect and multichannel state transitions are lock-heavy and easy to regress; behavior changes based on command type and retry context.
  - Resource cleanup is split across many `goto` paths and mixed buffer pools (`small`, `large`, `kmalloc`), so leak/double-free bugs are a maintenance risk.
  - Async read/write callbacks mutate retry/progress/credit state concurrently with transport completion.
- Study notes: trace the common lifecycle first: `*_plain_req_init` -> command-specific init -> `cifs_send_recv` / `cifs_call_async` -> validation/parser -> cleanup. Then study reconnect, CREATE contexts, and async I/O separately; those are the densest paths.
