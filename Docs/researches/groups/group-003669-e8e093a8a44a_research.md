## `sources/bpf-next/fs/smb/server/mgmt/user_session.h`
- Purpose: declares SMB session state for ksmbd, including SMB2/3 session identity, signing/encryption material, tree/RPC/file tracking, and preauthentication state used during SMB3.1.1 setup.
- Important symbols: `struct ksmbd_session` is the core object; `flags` currently exposes `CIFDS_SESSION_FLAG_SMB2`; `Preauth_HashValue`, `sess_key`, and SMB3 key arrays show this object carries auth and transport-security state. `struct channel` and `struct preauth_session` support multichannel and preauth-session staging.
- Dependencies: kernel containers/locking (`hlist`, `xarray`, `ida`, `rw_semaphore`, `atomic_t`) plus local SMB and NTLM definitions from `smb_common.h` and `ntlmssp.h`.
- Integration role: lookup/register/deregister APIs connect sessions to `ksmbd_conn`; tree connection ID helpers and RPC handle helpers suggest this object is the hub for per-session namespace and IPC-like state.
- Risks: lifetime is concurrency-heavy; multiple mutable collections and refcounted teardown mean callers must pair lookup/get/put correctly. Security-sensitive buffers live in-process and need disciplined zeroization in implementation.
- Study notes: read this with the `.c` implementing session lookup/teardown and with SMB2 session setup handlers; the struct layout reveals most server-side per-session responsibilities.

## `sources/bpf-next/fs/smb/server/misc.c`
- Purpose: miscellaneous SMB/path/time helpers: wildcard matching, filename/stream validation, share/path conversion, share-name casefolding, UTF-16 directory name conversion, and NT time conversions.
- Important symbols: `match_pattern()` implements case-insensitive `*`/`?` matching; `ksmbd_validate_filename()` and `parse_stream_name()` gate path components; `convert_to_nt_pathname()` and `convert_to_unix_name()` map between share-relative Windows and Unix paths; `ksmbd_NTtimeToUnix()` and `ksmbd_UnixTimeToNT()` bridge SMB/NTFS timestamps.
- Dependencies: VFS/path helpers (`d_path`, `kstat`), Unicode casefolding (`utf8_casefold`), NLS conversion (`smbConvertToUTF16`), and share config via `struct ksmbd_share_config`.
- Integration role: these are low-level normalization/validation routines likely used across create/query/info paths and share lookup; they sit on correctness boundaries between SMB wire format and Linux pathname semantics.
- Risks: `match_pattern()` explicitly omits DOS wildcard semantics; `parse_stream_name()` assumes a stream suffix format and mutates input with `strsep`; path-prefix checks in `convert_to_nt_pathname()` are security-relevant and rely on `share->path` being canonical.
- Study notes: compare callers of `ksmbd_validate_filename`, `parse_stream_name`, and the path conversion functions to understand where name normalization happens relative to permission checks.

## `sources/bpf-next/fs/smb/server/misc.h`
- Purpose: public declarations for the helpers in `misc.c`, plus procfs helper declarations when `CONFIG_PROC_FS` is enabled.
- Important symbols/configuration: `KSMBD_DIR_INFO_ALIGNMENT`, `NTFS_TIME_OFFSET`, and the `ksmbd_const_name` proc-display helper type. The header also provides no-op inline proc helpers when procfs is disabled.
- Dependencies: forward declarations keep compile-time coupling light; `unicode_map`, `path`, `timespec64`, and procfs types are consumed by many server modules.
- Integration role: this is a shared utility surface for pathname conversion, time conversion, and optional proc reporting.
- Risks: the proc API is conditionally compiled, so users must not assume proc objects exist at runtime. `NTFS_TIME_OFFSET` is ABI-sensitive; changing it would break timestamp conversion semantics.
- Study notes: this header is a good map of “generic server helper” functionality; pair each declaration with its main caller to see how broadly these helpers are reused.

## `sources/bpf-next/fs/smb/server/ndr.c`
- Purpose: implements NDR-like serialization/deserialization for extended attribute payloads: DOS attributes, POSIX ACL metadata, and NT ACL blobs.
- Important symbols: `struct ndr` is a simple growable blob writer/reader; helper writers/readers (`ndr_write_int*`, `ndr_read_int*`, `ndr_write_string`, etc.) enforce little-endian encoding and alignment. Exported entry points are `ndr_encode_dos_attr`, `ndr_decode_dos_attr`, `ndr_encode_posix_acl`, `ndr_encode_v4_ntacl`, and `ndr_decode_v4_ntacl`.
- Dependencies: xattr-specific structs (`xattr_dos_attrib`, `xattr_smb_acl`, `xattr_ntacl`), inode/idmap helpers, and kernel allocators. Layout conventions depend on SMB/NDR-compatible consumers elsewhere.
- Integration role: this file is an ABI boundary between in-kernel metadata and on-disk or xattr-stored binary descriptors used by ksmbd to persist DOS/ACL state.
- Risks: manual offset/alignment management is fragile; most encoders allocate fixed initial buffers and grow in 1 KiB chunks. Decode paths validate versions and bounds, but some data is intentionally skipped, so compatibility depends on stable external layout. Memory ownership of `n->data` and decoded `acl->sd_buf` is left to callers.
- Study notes: trace the exact xattr formats expected by ksmbd VFS code; `version` handling shows coexistence of multiple persisted metadata layouts.

## `sources/bpf-next/fs/smb/server/ndr.h`
- Purpose: declares the minimal NDR buffer type and exported encode/decode entry points for DOS attr, POSIX ACL, and NT ACL handling.
- Important symbols: `struct ndr { data, offset, length }` and `NDR_NTSD_OFFSETOF`, which likely anchors security descriptor offsets in related code. It also declares `ndr_encode_v3_ntacl()` without an implementation in the visible subset.
- Dependencies: relies on external xattr/inode/idmap types supplied by other SMB/VFS headers.
- Integration role: shared ABI-facing contract for code that needs to serialize or deserialize security metadata.
- Risks: the header exposes raw buffer management rather than an opaque API, so callers can misuse `offset/length`. The undeclared visible implementation for `ndr_encode_v3_ntacl()` suggests important behavior exists elsewhere.
- Study notes: treat this as the serialization API surface; check all call sites to see which metadata versions are still actively used.

## `sources/bpf-next/fs/smb/server/ntlmssp.h`
- Purpose: protocol constants and packed wire structs for NTLMSSP negotiation/authentication, plus per-session NTLM auth working state.
- Important symbols: negotiate flags such as `NTLMSSP_NEGOTIATE_SIGN`, `NTLMSSP_NEGOTIATE_TARGET_INFO`, `NTLMSSP_NEGOTIATE_128`; packed wire structs `security_buffer`, `negotiate_message`, `challenge_message`, `authenticate_message`, `target_info`, `ntlmv2_resp`; and `struct ntlmssp_auth`.
- Dependencies: endian types and SMB key sizes; `CIFS_KEY_SIZE`, `CIFS_CRYPTO_KEY_SIZE`, and related constants are reused by session/auth code.
- Integration role: defines the binary layout that session setup/authentication code must parse and emit exactly; `struct ksmbd_session` includes `sess_key` sized from this header.
- Risks: these structures are ABI-critical and packed; any layout drift breaks interop. Flag handling is subtle because some capability combinations control signing/sealing/session key derivation.
- Study notes: read alongside session setup/auth implementation. The header alone shows which NTLMSSP features the server expects to negotiate.

## `sources/bpf-next/fs/smb/server/oplock.c`
- Purpose: implements oplock and lease lifecycle management: grant, break, downgrade, lookup, notification dispatch, durable-handle lease checks, and global lease-table bookkeeping.
- Important symbols: `alloc_opinfo`, `opinfo_get/opinfo_put`, `smb_grant_oplock`, `oplock_break`, `smb_break_all_*`, `parse_lease_state`, `smb2_find_context_vals`, `lookup_lease_in_table`, and durable/create-context response builders (`create_lease_buf`, `create_durable_*`, `create_posix_rsp_buf`).
- Dependencies: deep coupling to `ksmbd_file`, `ksmbd_inode`, `ksmbd_work`, `ksmbd_conn`, SMB2 create/oplock protocol structs, share/session management, and global server workqueue/async response infrastructure.
- Integration role: this is the core coherence layer between SMB caching semantics and Linux file opens. It mediates file-open concurrency, sends SMB2 oplock/lease break notifications, and populates create response contexts.
- Risks: concurrency is the main hazard. The code mixes RCU, spinlocks, rwsems, wait queues, and atomics; correctness depends on publication order (`o_fp` before list insertion), reference counts, and pending-break bits. Lease semantics depend on exact SMB state transitions and can easily regress interop or durable reconnect behavior.
- Study notes: follow `smb_grant_oplock()` first, then `oplock_break()`, then lease-table helpers. The comments around publication ordering are especially important for understanding races fixed in this code.

## `sources/bpf-next/fs/smb/server/oplock.h`
- Purpose: declarations and data structures for oplock/lease handling, create-context parsing/building, and durable-handle validation.
- Important symbols: state constants (`OPLOCK_ACK_WAIT`, transition flags), `struct lease_ctx_info`, `struct lease_table`, `struct lease`, `struct oplock_info`, and request/response helper prototypes for lease and durable contexts.
- Dependencies: `smb_common.h` provides SMB constants and types; this header also depends on many opaque ksmbd types (`ksmbd_work`, `ksmbd_file`, `ksmbd_inode`, `ksmbd_user`, `ksmbd_conn`).
- Integration role: the header defines the in-memory state machine objects used by `oplock.c` and by SMB2 open/break handlers elsewhere.
- Risks: `struct oplock_info` is shared across async notification, file close, and open paths; fields like `pending_break`, `breaking_cnt`, and `o_fp` are race-sensitive. The API surface is broad enough that misuse by callers is possible.
- Study notes: use this header as the glossary for the oplock state machine before reading the implementation.

## `sources/bpf-next/fs/smb/server/proc.c`
- Purpose: procfs exposure for ksmbd runtime stats and per-CPU counters, plus proc tree initialization/cleanup.
- Important symbols: global `ksmbd_counters`, `ksmbd_proc_create()`, `proc_show_ksmbd_stats()`, `ksmbd_proc_init()`, `ksmbd_proc_reset()`, and `ksmbd_proc_cleanup()`. The request-name table maps SMB2 command codes to proc output labels.
- Dependencies: procfs/seq_file APIs, `server_conf`, stats helpers (`ksmbd_counter_sum`, `percpu_counter_*`), and SMB2 command constants.
- Integration role: observability plumbing. `server.c` initializes procfs early and creates a `sessions` directory, while this file owns top-level `/proc/fs/ksmbd/server` style reporting.
- Risks: counter init is partially incremental, so failure paths must destroy already-initialized counters; `ksmbd_proc_cleanup()` handles that. Proc output format is effectively user-visible API once shipped.
- Study notes: useful for understanding which server metrics are considered stable and important enough to expose.

## `sources/bpf-next/fs/smb/server/server.c`
- Purpose: top-level ksmbd server lifecycle and request-dispatch engine: init/shutdown, control work, sysfs control class, per-request processing, transport callbacks, and global config ownership.
- Important symbols: global `server_conf`, `__handle_ksmbd_work()`, `__process_request()`, `queue_ksmbd_work()`, `server_ctrl_handle_init/reset`, `ksmbd_server_init`, and `ksmbd_server_exit`. Sysfs attributes are `stats`, `kill_server`, and `debug`.
- Dependencies: almost every subsystem: connection transport, session management, oplocks, crypto, IPC, workqueues, auth, stats, and protocol ops. It relies on per-connection `ops/cmds` tables set by SMB dialect code.
- Integration role: central orchestrator. It validates connection state, dispatches SMB commands, applies signing/encryption rules, manages server state transitions, and orders subsystem startup/shutdown.
- Risks: lifecycle ordering is critical. Initialization has a long unwind chain; shutdown must sequence proc/sysfs, transport, crypto, global file tables, inode hash, and deferred connection releases correctly. Request handling mixes sync and async paths and must always drop `tcon`, session refs, and connection request counts.
- Study notes: read this file after `smb2ops.c` and `smb2misc.c`; it shows how protocol-specific handlers plug into the generic worker pipeline.

## `sources/bpf-next/fs/smb/server/server.h`
- Purpose: declares server-global configuration/state and public control helpers.
- Important symbols: server state enum, config-string indices, and `struct ksmbd_server_config`, which holds protocol limits, signing/auth config, domain SID, connection limits, runtime timestamps, and three mutable strings (`netbios`, `server string`, `work group`).
- Dependencies: `smbacl.h` for `struct smb_sid`; runtime checks use atomic-ish `READ_ONCE` on `server_conf.state`.
- Integration role: shared control-plane header used by config, stats, and protocol initialization code.
- Risks: `server_conf` is global mutable state accessed across many threads; only some fields are protected by explicit locking in the visible code. String lifetime is manually managed.
- Study notes: use this as the schema for tuning and runtime reporting; the presence of `dh_task`, inflight limits, and interface binding flags hints at broader server control features outside this subset.

## `sources/bpf-next/fs/smb/server/smb2misc.c`
- Purpose: validates SMB2 request framing, structure sizes, variable-length buffer placement, and credit-charge rules; also exposes SMB2 negotiate request dispatch.
- Important symbols: `smb2_req_struct_sizes`, `has_smb2_data_area`, `smb2_get_data_area_len()`, `smb2_calc_size()`, `smb2_validate_credit_charge()`, and exported `ksmbd_smb2_check_message()`.
- Dependencies: SMB2 protocol struct layouts from `smb_common.h`, status codes, session/connection state, and RFC1002 framing helpers.
- Integration role: this is a defensive parser at the protocol boundary. `server.c` calls `ksmbd_verify_smb_message()`, and this file provides SMB2-specific structural validation before command dispatch.
- Risks: parser correctness directly affects security. The code carefully bounds offsets, lengths, compound `NextCommand`, lock array sizing, and credits; any gap could enable malformed request handling or resource abuse. Some compatibility exceptions are intentionally lenient for real-world clients.
- Study notes: this file is key to understanding what ksmbd considers a valid SMB2 PDU and where it tolerates non-ideal client behavior.

## `sources/bpf-next/fs/smb/server/smb2ops.c`
- Purpose: defines SMB2/SMB3 dialect capability tables, per-dialect operation vectors, command dispatch tables, and tunable max I/O/credit settings.
- Important symbols: `smb21_server_values`, `smb30_server_values`, `smb302_server_values`, `smb311_server_values`; ops tables `smb2_0_server_ops`, `smb3_0_server_ops`, `smb3_11_server_ops`; dispatch table `smb2_0_server_cmds`; and init functions `init_smb2_1_server`, `init_smb3_0_server`, `init_smb3_02_server`, `init_smb3_11_server`.
- Dependencies: auth/signing/encryption helpers, server globals (`server_conf.flags`), stats, and all command handlers referenced in `smb2_0_server_cmds`.
- Integration role: this is the protocol-plug-in layer consumed by connections and the generic request engine in `server.c`. It selects dialect capabilities, crypto behavior, and which commands are implemented.
- Risks: capability bits are negotiated from both global config and client caps; mistakes here change on-wire behavior. The SMB3.0 encryption logic sets encryption capability in two branches, so readers need to examine precedence carefully. Dispatch table completeness determines which SMB2 commands are reachable.
- Study notes: start here to understand dialect differences: lease context sizes, durable handle support, signing algorithms, encryption hooks, and feature flags are all encoded in these tables.
