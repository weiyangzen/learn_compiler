# Research: sources/bpf-next/fs/smb/client/smb2ops.c

Source group: `group-003665-c3fca1155027`
Grouped report: `Docs/researches/groups/group-003665-c3fca1155027_research.md`

## `sources/bpf-next/fs/smb/client/smb2ops.c`

- **Purpose:** central SMB2/SMB3 dialect-specific operations layer for the Linux CIFS client. It implements request-credit accounting, MID tracking, compound request helpers, directory/file metadata flows, leases/oplocks, server-side copy/clone/zero/fallocate behavior, DFS/ACL/xattr helpers, SMB3 encryption/decryption, and finally publishes per-dialect `smb_version_operations` / `smb_version_values` tables.

- **Important symbols and configuration:**
  - Credit flow: `change_conf()`, `smb2_add_credits()`, `smb2_set_credits()`, `smb2_wait_mtu_credits()`, `smb2_adjust_credits()`. These manage `server->credits`, `echo_credits`, `oplock_credits`, `in_flight`, reconnect instances, and wakeups.
  - MID handling: `smb2_get_next_mid()`, `smb2_revert_current_mid()`, `__smb2_find_mid()`, `smb2_find_dequeue_mid()`.
  - Negotiated I/O sizing: `smb2_negotiate_*size()`, `smb3_negotiate_*size()`, with RDMA-specific caps under `CONFIG_CIFS_SMB_DIRECT`.
  - Server interface discovery / multichannel inputs: `parse_server_interfaces()`, `SMB3_request_interfaces()`.
  - Compound metadata/query helpers: `smb2_query_info_compound()`, `smb2_ioctl_query_info()`, `smb2_queryfs()`, `smb311_queryfs()`, `smb2_query_dir_first()`.
  - Extended attributes under `CONFIG_CIFS_XATTR`: `smb2_query_eas()`, `smb2_set_ea()`, `move_smb2_ea_to_cifs()`.
  - File extent and allocation behavior: `smb2_copychunk_range()`, `smb2_duplicate_extents()`, `smb3_zero_range()`, `smb3_punch_hole()`, `smb3_simple_falloc()`, `smb3_collapse_range()`, `smb3_insert_range()`, `smb3_fiemap()`, `smb3_llseek()`.
  - Lease/oplock state: `smb2_set_oplock_level()`, `smb21_set_oplock_level()`, `smb3_set_oplock_level()`, `smb3_downgrade_oplock()`, lease create/parse helpers.
  - SMB3 crypto path: `fill_transform_hdr()`, `crypt_message()`, `smb3_init_transform_rq()`, `decrypt_raw_data()`, `receive_encrypted_read()`, `receive_encrypted_standard()`, `smb3_receive_transform()`.
  - Dialect dispatch tables: `smb20_operations`, `smb21_operations`, `smb30_operations`, `smb311_operations`, plus `smb20/21/30/302/311/default` value tables.
  - Feature gating is explicit with `CONFIG_CIFS_XATTR`, `CONFIG_CIFS_SMB_DIRECT`, `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, `CONFIG_CIFS_DEBUG2`, `CONFIG_CIFS_DFS_UPCALL`.

- **Dependencies visible here:**
  - Heavy reliance on external CIFS/SMB request builders and transport helpers: `SMB2_*`, `SMB311_*`, `compound_send_recv()`, `cifs_read_from_socket()`, `cifs_read_iter_from_socket()`, `cifs_discard_remaining_data()`, `map_smb2_to_linux_error()`.
  - Uses CIFS core data structures like `TCP_Server_Info`, `cifs_tcon`, `cifs_ses`, `cifsFileInfo`, `cifsInodeInfo`, `mid_q_entry`.
  - Integrates with kernel networking/fs/crypto subsystems: wait queues, spinlocks, `iov_iter`, `folio_queue`, `netfs`, `fscache`, `crypto_aead`, workqueues, `copy_{to,from}_user`, ACL/DFS helpers.
  - Depends on many on-wire SMB2/SMB3 structures and FSCTLs: lease contexts, transform headers, copychunk, duplicate extents, snapshot enumeration, notify, sparse/zero-data, allocated-ranges.

- **Integration role:**
  - This file is effectively the dialect vtable implementation for the SMB client. Higher layers can switch behavior by assigning one of the exported `smb_version_operations` tables rather than branching per dialect at every callsite.
  - It also defines ABI-relevant wire-format handling for encryption headers, lease contexts, query-info/ioctl compounds, snapshot arrays, EA layouts, and copychunk/duplicate-extents requests and responses.

- **Risks / tricky areas:**
  - Credit logic is concurrency-heavy and reconnect-aware; wrong `instance` handling or `in_flight` accounting can deadlock or mis-budget requests.
  - Many parsers consume server-controlled lengths/offsets (`Next`, data offsets, response buffer lengths, transform sizes); the code has validation, but these paths remain high-risk.
  - Compound replay logic is duplicated across several helpers and depends on careful cleanup of request/response buffers on every error path.
  - Encryption/offload paths juggle MIDs, buffers, folio queues, and worker-thread completion; lifetime bugs here would be subtle.
  - File-space manipulation (`zero`, `punch_hole`, `collapse`, `insert`, simple fallocate) has strong page-cache / remote-size coherency requirements and explicitly invalidates/truncates cache to stay correct.
  - `smb2_ioctl_query_info()` exposes privileged passthrough FSCTL/SET_INFO behavior to userspace and enforces `CAP_SYS_ADMIN`; this is a sensitive boundary.

- **Study notes:**
  - Start from the four `smb*_operations` tables at the bottom; they show which helper is actually active per dialect.
  - Then trace three major themes: credit/MID lifecycle, compound open-query-close helpers, and SMB3 transform crypto receive/send paths.
  - For protocol capability differences, compare `smb21_operations` vs `smb30_operations` vs `smb311_operations`, and `smb21_values` vs `smb3*values`.
  - Tracepoints (`trace_smb3_*`) and `cifs_dbg()` calls are dense and useful for reconstructing intended state transitions during debugging.
