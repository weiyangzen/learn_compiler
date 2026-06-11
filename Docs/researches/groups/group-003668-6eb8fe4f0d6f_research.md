## `sources/bpf-next/fs/smb/common/smb2status.h`
- Purpose: central SMB2/NTSTATUS constant catalog for client/server code, with values sourced from MS-ERREF and stored as little-endian 32-bit constants.
- Important symbols: `STATUS_SEVERITY_*`, `struct ntstatus`, and the large `STATUS_*`/`RPC_NT_*`/`DBG_*` macro set. Comments map each NT status to an expected Linux errno for later table generation.
- Dependencies: relies on kernel endian helpers/types like `cpu_to_le32`, `__le32`, `__constant_cpu_to_le32`.
- Integration role: shared protocol vocabulary for SMB error decoding/translation; the comment explicitly says the trailing errno annotations feed `smb2_error_map_table` generation elsewhere.
- Risks: this file is effectively protocol ABI data. Wrong numeric values, wrong endianness, duplicates, or stale errno comments would silently skew error handling across the stack. It is also easy to miss that many “warning/informational” statuses intentionally map to nonzero Linux errors.
- Study notes: the top bit layout comment is useful when decoding unknown values manually. There is one preserved spec typo (`STATUS_MCA_OCCURED`) and at least one repeated numeric FS firewall value (`STATUS_FWP_TOO_MANY_BOOTTIME_FILTERS` / `STATUS_FWP_TOO_MANY_CALLOUTS`) worth treating as spec-compatibility, not accidental cleanup.

## `sources/bpf-next/fs/smb/common/smbacl.h`
- Purpose: wire-format definitions for Windows security descriptors, ACLs, ACEs, and SIDs used by SMB ACL/xattr handling.
- Important symbols: ACE type/flag macros, SID sizing constants, `DOMAIN_USER_RID_LE`, enums for generic ACE result and SID semantic types, plus packed structs `smb_ntsd`, `smb_sid`, `smb_acl`, `smb_ace`.
- Dependencies: kernel integer/endian types (`__u8`, `__le16`, `__le32`) and packed layout; no functions here.
- Integration role: shared on-the-wire schema between ACL parsing/serialization code and SMB security descriptor operations.
- Risks: `struct smb_sid` embeds the max subauthority array, so callers must honor `num_subauth` rather than assuming the whole array is valid. Packed structs make alignment-sensitive direct access risky on some architectures if copied improperly.
- Study notes: `SID_STRING_BASE_SIZE` and `SID_STRING_SUBAUTH_SIZE` document exact sizing assumptions for textual SID conversion; `CIFS_SID_BASE_SIZE` is the fixed part before variable subauthorities.

## `sources/bpf-next/fs/smb/common/smbfsctl.h`
- Purpose: defines SMB/CIFS FSCTL/IOCTL codes and reparse-tag constants that map to Windows FSCC/SMB2 protocol operations.
- Important symbols: bit masks for FSCTL layout, many `FSCTL_*` operation codes, `IO_REPARSE_TAG_*` constants, `IS_REPARSE_TAG_NAME_SURROGATE(tag)`, and `SMB2_0_IOCTL_IS_FSCTL`.
- Dependencies: pure macro header; depends on callers understanding Windows FSCTL encoding.
- Integration role: shared protocol constants for server/client request dispatch, reparse-point handling, copy offload, oplocks, integrity operations, named pipes, snapshots, and network interface queries.
- Risks: many comments say “BB add struct”, meaning codes exist before payload structures are defined locally; misuse of these codes without matching buffer layouts would break interoperability. Numeric correctness matters because these are wire-visible control codes.
- Study notes: the header groups codes by device/access/function/method composition, which helps derive or verify unknown constants; the reparse tag list includes Windows, DFS, NFS, Azure File Sync, AF_UNIX, and WSL tags.

## `sources/bpf-next/fs/smb/common/smbglob.h`
- Purpose: shared SMB protocol-version capability descriptor and a few protocol framing helpers/constants.
- Important symbols: `struct smb_version_values`, `get_rfc1002_len()`, `inc_rfc1001_len()`, SMB version string macros, `CIFS_DEFAULT_IOSIZE`, `MAX_CIFS_SMALL_BUFFER_SIZE`.
- Dependencies: endian helpers for RFC1002 length field (`be32_to_cpu`, `be32_add_cpu`) and kernel scalar types.
- Integration role: lets dialect-specific code publish limits, header sizes, lock op codes, capability bits, signing settings, and create-context sizes through one struct.
- Risks: RFC1002 helpers assume the first 4 bytes are a big-endian length field with the top byte masked out; passing arbitrary buffers would corrupt state. `struct smb_version_values` is a high-impact contract because many subsystems likely read sizing and capability fields from it.
- Study notes: `header_size` vs `max_header_size`, and the multiple `create_*_size` fields, indicate this struct is used to parameterize dialect-specific request/response construction.

## `sources/bpf-next/fs/smb/server/Kconfig`
- Purpose: kernel configuration entrypoints for enabling the ksmbd SMB3 server and optional features.
- Important symbols/config: `SMB_SERVER`, `SMB_SERVER_SMBDIRECT`, `SMB_SERVER_CHECK_CAP_NET_ADMIN`, `SMB_SERVER_KERBEROS5`.
- Dependencies: `SMB_SERVER` depends on `INET`, `MULTIUSER`, `FILE_LOCKING`; selects a large crypto/NLS/ASN.1 stack. SMB Direct adds `INFINIBAND` dependencies.
- Integration role: controls which codepaths compile and which protocol/security features are available, especially RDMA and Kerberos/SPNEGO behavior.
- Risks: feature surface is partly compile-time. For example, disabling `SMB_SERVER_KERBEROS5` changes fixed GSS blob content and removes Kerberos auth support entirely; enabling SMB Direct without full RDMA stack would be invalid.
- Study notes: help text shows ksmbd is paired with userspace `ksmbd-tools`; the kernel server is not standalone for configuration/auth management.

## `sources/bpf-next/fs/smb/server/Makefile`
- Purpose: build graph for the `ksmbd` kernel module.
- Important symbols/config: `obj-$(CONFIG_SMB_SERVER) += ksmbd.o`, the `ksmbd-y` object list, ASN.1 generated-object dependencies, and optional `transport_rdma.o` / `proc.o`.
- Dependencies: generated ASN.1 C/H files for SPNEGO tokens are explicit prerequisites for `asn1.o` and the decoder objects.
- Integration role: defines the server’s link composition and conditional feature objects.
- Risks: build correctness depends on generated ASN.1 artifacts existing and matching the parser callbacks in `asn1.c`; optional objects are tightly tied to Kconfig symbols.
- Study notes: the module is split into protocol, auth, VFS, transport, management, and ASN.1/SPNEGO layers; `smb_common.o` bridges common/shared SMB logic into server code.

## `sources/bpf-next/fs/smb/server/asn1.c`
- Purpose: SPNEGO/ASN.1 BER decode and encode helpers for SMB session setup authentication blobs.
- Important symbols: `ksmbd_decode_negTokenInit()`, `ksmbd_decode_negTokenTarg()`, `build_spnego_ntlmssp_neg_blob()`, `build_spnego_ntlmssp_auth_blob()`, OID callbacks `ksmbd_gssapi_this_mech()`, `ksmbd_neg_token_init_mech_type()`, token capture helpers.
- Dependencies: kernel OID registry (`look_up_OID`, `sprint_oid`), generated ASN.1 decoders, `struct ksmbd_conn`, auth mechanism constants from `auth.h`, allocation via `KSMBD_DEFAULT_GFP`.
- Integration role: decodes client SPNEGO mech lists/tokens into `ksmbd_conn` fields and builds server SPNEGO replies wrapping NTLMSSP blobs.
- Risks: `encode_asn_tag()` manually computes BER lengths and nested tags; any length bug would produce malformed auth blobs. `ksmbd_neg_token_alloc()` overwrites `conn->mechToken` without local cleanup, so lifecycle correctness depends on higher-level connection teardown.
- Study notes: supported auth OIDs are NTLMSSP, Microsoft Kerberos, Kerberos, and Kerberos U2U; the first advertised mech becomes `preferred_auth_mech`. The hardcoded NTLMSSP OID string is used only for reply construction.

## `sources/bpf-next/fs/smb/server/asn1.h`
- Purpose: small public header for SPNEGO decode/build entrypoints.
- Important symbols: prototypes for `ksmbd_decode_negTokenInit`, `ksmbd_decode_negTokenTarg`, `build_spnego_ntlmssp_neg_blob`, `build_spnego_ntlmssp_auth_blob`.
- Dependencies: depends on `struct ksmbd_conn`, `u16`, and callers including the right type definitions beforehand.
- Integration role: separates the ASN.1 implementation from SMB session/auth code that consumes or emits security blobs.
- Risks: no forward declaration of `struct ksmbd_conn` here, so include ordering matters.
- Study notes: interface is intentionally narrow; all lower-level ASN.1 callbacks stay private to `asn1.c`.

## `sources/bpf-next/fs/smb/server/auth.c`
- Purpose: core authentication, signing, key-derivation, preauth-hash, and message encryption logic for ksmbd.
- Important symbols: static `NEGOTIATE_GSS_HEADER`; NTLMv2 path via `calc_ntlmv2_hash()`, `ksmbd_auth_ntlmv2()`, NTLMSSP blob decode/build helpers; Kerberos bridge `ksmbd_krb5_authenticate()`; signing functions `ksmbd_sign_smb2_pdu()` and `ksmbd_sign_smb3_pdu()`; KDF functions for SMB3 signing/encryption keys; `ksmbd_gen_preauth_integrity_hash()`; AEAD path `ksmbd_crypt_message()`.
- Dependencies: Linux crypto APIs (HMAC-MD5/SHA256, SHA512, AES-CMAC, AEAD GCM/CCM, ARC4), FIPS gate, Unicode conversion helpers, session/connection management, IPC bridge for Kerberos/userspace auth, crypto context pool, SMB protocol helpers/macros.
- Integration role: sits on the hot path of SMB2 SESSION_SETUP, signing verification/generation, SMB 3.x key schedule, and transform-header encryption/decryption.
- Risks: several security-sensitive manual parsers validate offsets/lengths against `blob_len`; any missed bound check would be severe. NTLMv2 is disabled in FIPS mode. `ksmbd_build_ntlmssp_challenge_blob()` uses the NetBIOS name for multiple AV pairs, which is protocol-driven but easy to misread. `ksmbd_init_sg()` handles vmalloc-backed iov pages manually, so scatterlist construction bugs would break crypto or corrupt memory.
- Study notes: SMB 3.0 and 3.1.1 derive keys from different labels/contexts; 3.1.1 binds to preauth hash. Encryption key length switches between 128- and 256-bit based on negotiated cipher. Kerberos support is a userspace-assisted path, not in-kernel ticket validation.

## `sources/bpf-next/fs/smb/server/auth.h`
- Purpose: public auth/crypto interface and small auth constants.
- Important symbols: `AUTH_GSS_LENGTH`/`AUTH_GSS_PADDING` vary with `CONFIG_SMB_SERVER_KERBEROS5`; auth mech flags; prototypes for NTLMSSP parsing, Kerberos auth, signing, key derivation, preauth hashing, and message crypto.
- Dependencies: includes `ntlmssp.h`; forward-declares core ksmbd structs.
- Integration role: shared contract between session setup logic and auth implementation.
- Risks: compile-time Kerberos toggle changes packet layout constants, so callers must size buffers from these macros rather than hardcode values.
- Study notes: the header exposes both protocol parsing and post-auth cryptographic setup, reflecting how tightly SMB auth and transport security are coupled.

## `sources/bpf-next/fs/smb/server/connection.c`
- Purpose: lifecycle, registry, I/O loop, transport plumbing, procfs reporting, and teardown logic for live ksmbd connections.
- Important symbols: global `conn_list` and `conn_list_lock`; `ksmbd_conn_wq` deferred release queue; ref helpers `ksmbd_conn_get/put`; allocator/free path; request enqueue/dequeue; `ksmbd_conn_handler_loop()`; transport init/destroy; `stop_sessions()`.
- Dependencies: transport backends (`transport_tcp`, `transport_rdma`), misc/server helpers, hash table and waitqueue primitives, procfs if enabled.
- Integration role: the per-connection execution backbone. It owns request receive, status transitions, connection-global request accounting, and safe deferred destruction of transports/sockets.
- Risks: teardown is concurrency-heavy. The comments show a deliberate design to avoid freeing transports from RCU softirq or non-sleeping contexts. `stop_sessions()` still contains an inline last-ref free path separate from the workqueue release model, so this is a sensitive area for lifecycle changes.
- Study notes: `ksmbd_conn_handler_loop()` enforces RFC1002 framing, PDU size caps, dialect-dependent max message size, and inflight request limits before dispatching. `ksmbd_conn_free()` only frees thread-owned buffers immediately; full object release is refcounted and deferred.

## `sources/bpf-next/fs/smb/server/connection.h`
- Purpose: primary connection and transport data model plus connection state helpers.
- Important symbols: connection state enum values, `struct ksmbd_conn_stats`, `struct ksmbd_conn`, `struct ksmbd_conn_ops`, `struct ksmbd_transport_ops`, `struct ksmbd_transport`, inline status getters/setters, transport timeout macros.
- Dependencies: kernel socket/networking headers, Unicode/NLS, workqueues, `smb_common.h`, `ksmbd_work.h`.
- Integration role: central shared header tying protocol handlers, transports, session tables, preauth state, auth negotiation, credits, and refcounted release work together.
- Risks: `struct ksmbd_conn` is large and cross-cutting; many subsystems reach into its fields directly. The comment labels `status` handling as a hack tied to incomplete multi-session support, so state semantics are fragile.
- Study notes: note the distinct counters `req_running`, `r_count`, and `refcnt`; they serve different purposes. `binding`, `cipher_type`, `signing_algorithm`, and `preauth_info` are key SMB 3.x multichannel/security fields.

## `sources/bpf-next/fs/smb/server/crypto_ctx.c`
- Purpose: pooled allocation/reuse layer for expensive AEAD crypto transforms.
- Important symbols: internal `crypto_ctx_list`, `alloc_aead()`, `ksmbd_find_crypto_ctx()`, `ksmbd_release_crypto_ctx()`, `ksmbd_crypto_ctx_find_gcm()`, `ksmbd_crypto_ctx_find_ccm()`, create/destroy functions.
- Dependencies: Linux AEAD crypto API and CPU-count-based throttling.
- Integration role: supports `auth.c` encryption/decryption without allocating a fresh `crypto_aead` per request.
- Risks: the pool is intentionally capped relative to `num_online_cpus()`, and callers may block waiting for an idle context. `avail_ctx` counts both idle and checked-out contexts, so pool accounting must stay balanced on every failure path.
- Study notes: only GCM and CCM are supported; the `ccmaes` array name is historical/misleading because it stores both.

## `sources/bpf-next/fs/smb/server/crypto_ctx.h`
- Purpose: public definition of pooled crypto context objects and lookup/release APIs.
- Important symbols: AEAD ID enum, `struct ksmbd_crypto_ctx`, `CRYPTO_GCM(c)`, `CRYPTO_CCM(c)`.
- Dependencies: Linux `crypto/aead.h`.
- Integration role: lets auth/encryption code request a reusable GCM or CCM transform holder without knowing pool internals.
- Risks: enum values start at 16, so `ccmaes` is sparsely indexed; this works because the array is sized to `CRYPTO_AEAD_MAX`, but it is easy to misread as a dense enum.
- Study notes: the header exposes only AEAD resources; signing/hash primitives are not pooled here.

## `sources/bpf-next/fs/smb/server/glob.h`
- Purpose: ksmbd-local global macros for debug logging, Unicode sizing, and default allocation flags.
- Important symbols: debug bitmask constants, `ksmbd_debug()`, `UNICODE_LEN(x)`, `KSMBD_DEFAULT_GFP`, `pr_fmt`.
- Dependencies: includes server-local `unicode.h` and `vfs_cache.h`; depends on global `ksmbd_debug_types`.
- Integration role: common utility header used throughout the server for logging and memory-allocation policy.
- Risks: `KSMBD_DEFAULT_GFP` includes `__GFP_RETRY_MAYFAIL`, which is a deliberate allocation policy choice with latency implications. `ksmbd_debug()` compiles to `pr_info`, so noisy debug categories can flood logs.
- Study notes: `pr_fmt` is optionally prefixed with `SUBMOD_NAME`, giving per-submodule log tagging when a source defines it.

## `sources/bpf-next/fs/smb/server/ksmbd_netlink.h`
- Purpose: userspace ABI definition for kernel-to-userspace ksmbd IPC over generic netlink.
- Important symbols: generic netlink name/version, request/response structs for heartbeat, startup/shutdown, login, share config, tree connect/disconnect, logout, RPC, SPNEGO auth; event enum; user/share/tree/RPC flag and status constants.
- Dependencies: kernel fixed-width integer types; no code except a helper for locating share path payload.
- Integration role: this is a hard ABI contract between ksmbd and its userspace management/auth daemon.
- Risks: struct layout and reserved padding are ABI-stable territory. Any field reordering or size change would break userspace tools. Flexible-array payload parsing depends on exact `payload_sz`/`veto_list_sz` discipline.
- Study notes: the file documents the architecture clearly: kernel server delegates account DB, share config, DCE/RPC services, and Kerberos/SPNEGO auth to userspace. `KSMBD_EVENT_*` request/response numbering intentionally pairs response = request + 1 in many cases.

## `sources/bpf-next/fs/smb/server/ksmbd_work.c`
- Purpose: allocation, cleanup, queueing, and response-iovec assembly for per-request `ksmbd_work` objects.
- Important symbols: `ksmbd_alloc_work_struct()`, `ksmbd_free_work_struct()`, pool/workqueue init/destroy, `ksmbd_queue_work()`, `ksmbd_iov_pin_rsp*()`, `allocate_interim_rsp_buf()`.
- Dependencies: kernel slab/workqueue APIs, connection IDA for async IDs, RFC1001 length helper from shared SMB code.
- Integration role: wraps one pending SMB request, including request/response buffers, compound state, async cancellation metadata, and outbound `kvec` layout.
- Risks: iovec growth is manual and stateful (`iov_idx`, `iov_cnt`, `iov_alloc_cnt`); mistakes here would corrupt response framing. `ksmbd_free_work_struct()` assumes ownership of several optional buffers and auxiliary reads, so double-ownership elsewhere would be unsafe.
- Study notes: first response iov slot is reserved for the 4-byte RFC1002 length field and is initialized lazily when pinning the first payload buffer.

## `sources/bpf-next/fs/smb/server/ksmbd_work.h`
- Purpose: per-request work structure definition and small buffer-navigation helpers.
- Important symbols: work state enum, `struct aux_read`, `struct ksmbd_work`, inline compound-buffer helpers `ksmbd_resp_buf_next/curr()` and `ksmbd_req_buf_next()`.
- Dependencies: workqueue primitives and forward declarations for connection/session/tree types.
- Integration role: shared request object between receive/dispatch/protocol handlers/writeback paths.
- Risks: buffer-navigation helpers do pointer arithmetic on `void *` plus SMB compound offsets; callers must ensure offsets are valid and response/request buffers are allocated.
- Study notes: the struct mixes transport concerns, compound SMB2 bookkeeping, security context (`saved_cred`), and async cancellation hooks, so it is the main execution context for a request handler.

## `sources/bpf-next/fs/smb/server/mgmt/ksmbd_ida.c`
- Purpose: small wrappers around Linux IDA allocation for SMB-specific ID constraints.
- Important symbols: `ksmbd_acquire_smb2_tid()`, `ksmbd_acquire_smb2_uid()`, `ksmbd_acquire_async_msg_id()`, generic `ksmbd_acquire_id()` / `ksmbd_release_id()`.
- Dependencies: Linux IDA API and `KSMBD_DEFAULT_GFP`.
- Integration role: enforces protocol-reserved ID exclusions centrally instead of scattering raw `ida_alloc*()` calls.
- Risks: `ksmbd_acquire_smb2_uid()` special-cases `0xFFFE` only after allocation, causing a second allocation without freeing the reserved result; that is intentional only if `0xFFFE` must stay permanently unavailable.
- Study notes: TIDs use a huge valid range excluding `0xFFFFFFFF`-style reserved endpoint; async IDs and generic IDs have no SMB-specific exclusions here.

## `sources/bpf-next/fs/smb/server/mgmt/ksmbd_ida.h`
- Purpose: declarations and protocol rationale for ID allocation helpers.
- Important symbols: comments documenting SMB2 TID/UID reserved values; prototypes matching `ksmbd_ida.c`.
- Dependencies: Linux slab/idr headers.
- Integration role: shared API for session/tree/async ID management.
- Risks: correctness is protocol-visible; reusing reserved values can break interoperability in subtle ways.
- Study notes: the comments are valuable because they explain why the wrapper exists rather than exposing raw IDA usage.

## `sources/bpf-next/fs/smb/server/mgmt/share_config.c`
- Purpose: fetch, cache, validate, and reference-count per-share configuration returned by userspace IPC.
- Important symbols: `shares_table`, `share_name_hash()`, `kill_share()`, `parse_veto_list()`, `share_config_request()`, `ksmbd_share_config_get()`, `ksmbd_share_veto_filename()`.
- Dependencies: userspace IPC for share config, Unicode/casefold helpers, FS credential override helpers, `kern_path()`, wildcard matching, connection unicode map.
- Integration role: bridges userspace share definitions into kernel-resident cached objects used by tree connect and path validation logic.
- Risks: share-name validation relies on casefolded equality if userspace sends back a name. The cached object owns both path strings and a held `struct path`; cleanup must stay balanced. Updating a stale share (`KSMBD_TREE_CONN_FLAG_UPDATE`) depends on deleting and re-fetching correctly.
- Study notes: veto patterns are stored as NUL-separated strings from userspace payload. Non-pipe shares get path resolution and optional trailing-slash normalization before caching.

## `sources/bpf-next/fs/smb/server/mgmt/share_config.h`
- Purpose: share configuration object definition plus mode/flag helper APIs.
- Important symbols: `struct ksmbd_share_config`, invalid UID/GID sentinels, `share_config_create_mode()`, `share_config_directory_mode()`, `test_share_config_flag()`, refcounted put/get declarations.
- Dependencies: hashtable/path/unicode kernel types.
- Integration role: common share metadata consumed by tree connects and VFS operations.
- Risks: `share_config_create_mode()` and `_directory_mode()` treat `posix_mode == 0` as “unset” via `?:`, which is intentional but means a literal mode `0` does not stay `0` through masking.
- Study notes: `veto_list` is opaque here; matching behavior lives in `share_config.c`.

## `sources/bpf-next/fs/smb/server/mgmt/tree_connect.c`
- Purpose: establish, track, look up, and tear down SMB tree connections (share mounts within a session).
- Important symbols: `ksmbd_tree_conn_connect()`, `ksmbd_tree_connect_put()`, `ksmbd_tree_conn_disconnect()`, `ksmbd_tree_conn_lookup()`, `ksmbd_tree_conn_session_logoff()`.
- Dependencies: share config cache, user/session state, userspace IPC tree-connect authorization, xarray storage, stats counters.
- Integration role: turns an SMB TREE_CONNECT request into a kernel tree object bound to a session and share configuration.
- Risks: tree connect state transitions (`TREE_NEW`, `TREE_CONNECTED`, `TREE_DISCONNECTED`) gate lookup visibility. Error paths must release acquired tree IDs and share refs correctly. Share config refresh on `KSMBD_TREE_CONN_FLAG_UPDATE` is a subtle live-reload path.
- Study notes: connection flags come from userspace policy, not just kernel-local checks. Lookup only returns fully connected trees and increments refcount atomically.

## `sources/bpf-next/fs/smb/server/mgmt/tree_connect.h`
- Purpose: tree connection state/type definitions and public management API.
- Important symbols: tree state enum, `struct ksmbd_tree_connect`, `struct ksmbd_tree_conn_status`, `test_tree_conn_flag()`.
- Dependencies: includes `ksmbd_netlink.h` for tree flag values.
- Integration role: shared header between SMB command handlers and tree/session management code.
- Risks: `maximal_access` and `posix_extensions` are stateful per-tree capabilities; they are declared here but populated elsewhere, so callers must not assume defaults imply negotiated support.
- Study notes: refcounting is explicit and independent from session storage ownership.

## `sources/bpf-next/fs/smb/server/mgmt/user_config.c`
- Purpose: user login/logout object construction around userspace IPC responses.
- Important symbols: `ksmbd_login_user()`, `ksmbd_alloc_user()`, `ksmbd_free_user()`, `ksmbd_anonymous_user()`, `ksmbd_compare_user()`.
- Dependencies: IPC login/logout requests, optional extension response for supplementary groups, memory allocation helpers.
- Integration role: converts netlink login responses into in-kernel `ksmbd_user` objects used by sessions and tree connects.
- Risks: `ksmbd_alloc_user()` trusts `resp->hash_sz` for allocation/copy sizing; correctness depends on ABI discipline. `ksmbd_compare_user()` compares passkey bytes using `u1->passkey_sz` without separately checking `u2->passkey_sz`, so equality assumes matching stored lengths for identical users.
- Study notes: user objects own the password-derived key material (`passkey`) used later for NTLMv2 auth, so cleanup uses plain `kfree`, not explicit sensitive wipe in this file.

## `sources/bpf-next/fs/smb/server/mgmt/user_config.h`
- Purpose: user object definition and tiny accessor/flag helpers.
- Important symbols: `struct ksmbd_user`, `user_guest()`, `set_user_flag()`, `test_user_flag()`, `user_passkey()`, `user_name()`, `user_uid()`, `user_gid()`.
- Dependencies: includes server `glob.h`, which indirectly exposes debug/memory macros and user flag definitions through other includes.
- Integration role: common user/session identity representation for auth, VFS credential override, and tree connection policy.
- Risks: `set_user_guest()` is an empty stub, suggesting either obsolete API surface or a placeholder; callers expecting it to mutate state would be wrong.
- Study notes: supplementary groups are stored in `sgid`/`ngroups` only when the extension response is present.

## `sources/bpf-next/fs/smb/server/mgmt/user_session.c`
- Purpose: global SMB session lifecycle management, including session tables, channels, RPC handles, preauth sessions, tree-ID allocation, procfs introspection, and reconnect/expire flows.
- Important symbols: global `session_ida` and `sessions_table`; procfs helpers; RPC handle management (`ksmbd_session_rpc_open/close/method`); `ksmbd_session_destroy()`, lookup/register/deregister helpers; `ksmbd_user_session_get/put()`; preauth helpers; `destroy_previous_session()`; session creation via `ksmbd_smb2_session_create()`.
- Dependencies: ID allocation, user/tree/share management, IPC RPC calls, connection state helpers, file-table and durable-handle helpers, stats.
- Integration role: the authoritative owner of SMB session objects across connections, including multichannel binding support and session expiration/reconnect semantics.
- Risks: this file is highly concurrency-sensitive: sessions live in both a global hash and per-connection xarrays, plus per-session channel xarrays. Destroy/reconnect paths change connection states across all channels and wait for in-flight requests to drain. Reference counts start at 2 on creation, so ownership assumptions matter.
- Study notes: only SMB2-style sessions are created here. Binding-aware lookups allow a session to be found outside the current connection, but only if the channel is registered. `destroy_previous_session()` implements durable reconnect-style semantics by expiring a matching previous session only after all related connections quiesce.
