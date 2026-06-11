# Research: sources/bpf-next/fs/smb/server/smb2pdu.c

Source group: `group-003670-84888240ff43`
Grouped report: `Docs/researches/groups/group-003670-84888240ff43_research.md`

## `sources/bpf-next/fs/smb/server/smb2pdu.c`
Purpose: core SMB2/SMB3 PDU implementation for `ksmbd`. It validates request headers/session/tree state, allocates and formats responses, negotiates dialect/security features, and dispatches most SMB2 commands (`NEGOTIATE`, `SESSION_SETUP`, `TREE_CONNECT`, `CREATE`, `QUERY_*`, `READ/WRITE`, `IOCTL`, locking, oplock/lease breaks, etc.) onto VFS, auth, transport, and share/session management layers.

Important symbols/configuration:
- Buffer/navigation helpers: `__wbuf`, `WORK_BUFFERS`, `ksmbd_req_buf_next`, `ksmbd_resp_buf_next`, chained-command offsets in `work->next_smb2_rcv_hdr_off` / `next_smb2_rsp_hdr_off`.
- Session/tree validation: `check_session_id`, `smb2_check_user_session`, `smb2_get_ksmbd_tcon`, `lookup_chann_list`.
- Error/response framing: `smb2_set_err_rsp`, `set_smb2_rsp_status`, `init_smb2_rsp_hdr`, `smb2_allocate_rsp_buf`, `smb2_set_rsp_credits`.
- Negotiation/auth: `smb2_handle_negotiate`, `assemble_neg_contexts` / `deassemble_neg_contexts`, `ntlm_negotiate`, `ntlm_authenticate`, optional `krb5_authenticate`, `generate_preauth_hash`.
- File lifecycle: `smb2_open`, `smb2_close`, `smb2_query_info`, `smb2_set_info`, `smb2_query_dir`, `smb2_read`, `smb2_write`, `smb2_flush`.
- Lock/oplock/lease: `smb2_lock`, `smb20_oplock_break_ack`, `smb21_lease_break_ack`.
- IOCTL/FSCTL: `smb2_ioctl`, `fsctl_copychunk`, `fsctl_query_iface_info_ioctl`, `fsctl_set_sparse`, `fsctl_query_allocated_ranges`.
- Signing/encryption: `smb2_check_sign_req`, `smb2_set_sign_rsp`, `smb3_check_sign_req`, `smb3_set_sign_rsp`, `smb3_encrypt_resp`, `smb3_decrypt_req`, `smb3_preauth_hash_rsp`.
- Global/runtime policy is heavily driven by `server_conf` flags such as signing mode, encryption flags, multichannel, durable handles, POSIX extensions, DOS attrs, named streams, oplocks, continuous availability.

Dependencies:
- Auth/security: `auth.h`, `asn1.h`, NTLM/SPNEGO/Kerberos helpers, ACL/security-descriptor builders from `smbacl.h`.
- Connection/session/share management: `connection.h`, `server.h`, `mgmt/*`, `stats.h`.
- VFS bridge: `vfs.h`, `vfs_cache.h`, Linux VFS/syscall/statfs/xattr/locking APIs.
- Transport backends: TCP, RDMA, IPC (`transport_tcp.h`, `transport_rdma.h`, `transport_ipc.h`).
- Protocol constants/structs: `smb_common.h`, `../common/smb2status.h`, `ndr.h`, plus many SMB2 create/query/info structures from headers.

Integration role:
- This is the main protocol glue layer between on-the-wire SMB2/3 PDUs and internal kernel-side operations.
- It translates SMB semantics to Linux semantics: desired access to open flags, DOS attrs to inode/xattr state, named streams to xattrs, security descriptors to POSIX/NT ACL storage, credits to connection accounting, oplocks/leases to internal lock/opinfo state.
- It also preserves protocol state across compound requests using `work->compound_*` fields and across multichannel/auth flows using per-session/per-connection signing and preauth state.

Risks:
- Extremely stateful file with many cross-subsystem invariants; compound request handling, multichannel binding, durable handle reconnect, and async cancel paths are easy regression points.
- Large amount of manual buffer/offset/length arithmetic for create contexts, EA blobs, query-dir packing, negotiate contexts, RDMA channel descriptors, and transform headers; boundary mistakes are high-impact.
- Error mapping is distributed and sometimes rewritten late; protocol-visible status behavior can drift from Linux error sources.
- Security-sensitive branches depend on subtle combinations of dialect, signing, encryption, guest status, binding, and `server_conf`; mistakes here affect auth integrity.
- Locking/concurrency is complex: session/channel xarrays, request lists, async work cancellation, oplock waits, blocked lock rollback, per-connection lock lists.
- Some behaviors are explicitly partial or TODO-like (`notify` unimplemented, compression unsupported, object-id handling dummy, quota/control info approximate).

Study notes:
- Read by flow: negotiate/session setup -> tree connect -> create/open -> query/set/read/write -> close/logoff.
- Track `struct ksmbd_work` fields carefully; many handlers branch differently for compounded vs standalone requests.
- The most protocol-dense routines are `smb2_handle_negotiate`, `smb2_sess_setup`, `smb2_open`, `smb2_query_dir`, `smb2_query_info`, `smb2_ioctl`, and `smb2_lock`.
- Pay attention to how SMB named streams are represented via xattrs and how DOS attributes / security descriptors are persisted via xattrs when share flags enable it.
- SMB3-specific features are spread across negotiation, auth, signing, encryption, and multichannel/channel-key handling rather than isolated in one block.
