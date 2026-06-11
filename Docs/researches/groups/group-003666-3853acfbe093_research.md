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

## `sources/bpf-next/fs/smb/client/smb2pdu.h`
- Purpose: SMB2/SMB3 PDU/type definitions and constants used by request builders/parsers, especially for CREATE contexts, directory info, ioctl payloads, and RDMA transform metadata.
- Important symbols/configuration:
  - Size constants: `SMB2_TRANSFORM_HEADER_SIZE`, `MAX_SMB2_HDR_SIZE`, `SMB2_READWRITE_PDU_HEADER_SIZE`, `MAX_SMB2_CREATE_RESPONSE_SIZE`, `SMB2_CREATE_IOV_SIZE`, `SMB2_IOCTL_IOV_SIZE`, `SMB2_QUERY_DIRECTORY_IOV_SIZE`.
  - RDMA transform structs: `smb2_rdma_transform`, `smb2_rdma_crypto_transform`.
  - Error/redirect payloads: `smb2_symlink_err_rsp`, `smb2_error_context_rsp`, `share_redirect_error_context_rsp`.
  - CREATE context structs used directly by `smb2pdu.c`: `crt_twarp_ctxt`, `crt_query_id_ctxt`, `crt_sd_ctxt`, `smb2_create_ea_ctx`, plus POSIX response types `create_posix_rsp`, `smb2_posix_info`, `smb2_posix_info_parsed`.
  - WSL xattr names and min/max EA response sizes.
- Dependencies: includes `cifsacl.h` and depends on many CIFS/SMB structs declared elsewhere (`create_context_hdr`, `smb2_hdr`, `smb3_sd`, `smb_sid`).
- Integration role: schema/header companion for `smb2pdu.c` and other protocol code; most of the request/response assembly logic in the `.c` file writes these packed layouts directly.
- Risks:
  - Almost everything is `__packed` and wire-format sensitive; field order and size changes would be ABI/protocol breaks.
  - Several structs contain variable-length tails, so callers must pair them with strict bounds checking.
- Study notes: use this file together with `smb2pdu.c`; the `.h` explains the exact binary layout while the `.c` shows how offsets, lengths, and alignment are populated.

## `sources/bpf-next/fs/smb/client/smb2proto.h`
- Purpose: public internal interface for SMB2/SMB3 client protocol code. It exposes operation entry points, helpers, and parsing/validation functions to the rest of the CIFS client.
- Important symbols/configuration:
  - Core transport/protocol helpers: `smb2_check_message`, `smb2_calc_size`, `smb2_get_data_area_len`, `smb2_verify_signature`, `smb2_check_receive`, `smb2_setup_request`, `smb2_setup_async_request`.
  - High-level SMB2 worker APIs: `SMB2_negotiate`, `SMB2_sess_setup`, `SMB2_tcon`, `SMB2_open`, `SMB2_ioctl`, `SMB2_read`, `SMB2_write`, `SMB2_query_directory`, `SMB2_set_*`, `SMB2_lock`, `SMB2_lease_break`, etc.
  - Reconnect/replay and multichannel helpers: `smb2_reconnect_server`, `smb2_set_replay`, `smb2_should_replay`.
  - POSIX-specific parse/query helpers: `smb311_posix_mkdir`, `SMB311_posix_qfs_info`, `posix_info_parse`, `posix_info_sid_size`.
  - KUnit-only error-map test exposure under `CONFIG_SMB_KUNIT_TESTS`.
- Dependencies: pulls in `linux/nls.h`, `linux/key-type.h`, and `cached_dir.h`; all major CIFS structures are referenced by pointer.
- Integration role: boundary between SMB2 implementation files and the wider client; this header shows what functionality other modules are expected to call.
- Risks:
  - Very broad surface area; changes here ripple across many files.
  - Several APIs expose raw wire buffers or caller-managed memory, so ownership conventions matter.
- Study notes: this file is the quickest map of the SMB2 subsystem. Follow prototypes into `smb2pdu.c` for request logic and `smb2transport.c` for signing/mid handling.

## `sources/bpf-next/fs/smb/client/smb2transport.c`
- Purpose: SMB2/SMB3 transport-side mechanics for request setup, MID allocation, signing-key lookup, message signing/verification, and AEAD crypto object allocation.
- Important symbols/configuration:
  - Signing key lookup differs by dialect:
    - `smb2_get_sign_key()` pulls the SMB2/2.1 session key (`ses->auth_key.response`).
    - `smb3_get_sign_key()` handles SMB3 multichannel by selecting either session signing key or per-channel signing key.
  - KDF path: `generate_key()`, `generate_smb30signingkey()`, `generate_smb311signingkey()`, and `generate_smb3signingkey()` derive signing/encryption/decryption keys from session key material and preauth hash.
  - Request setup: `smb2_seq_num_into_buf()`, `smb2_mid_entry_alloc()`, `smb2_get_mid_entry()`, `smb2_setup_request()`, `smb2_setup_async_request()`.
  - Signature paths: `smb2_calc_signature()` for HMAC-SHA256, `smb3_calc_signature()` for AES-CMAC, `smb2_sign_rqst()`, `smb2_verify_signature()`.
  - `smb3_crypto_aead_allocate()` lazily allocates GCM/CCM AEAD transforms based on negotiated cipher.
- Dependencies:
  - CIFS global locking/session lists (`cifs_tcp_ses_lock`, `pending_mid_q`).
  - Crypto helpers: HMAC-SHA256, AES-CMAC, AEAD allocators.
  - Request signing relies on `__cifs_calc_signature()` and request vector layout conventions.
- Integration role: this file sits beneath `smb2pdu.c`; once PDUs are assembled, these helpers assign message IDs, track in-flight requests, sign outgoing messages, and verify responses.
- Risks:
  - Multichannel key selection is subtle; binding vs established-channel logic changes which signing key is valid.
  - MID lifecycle and `revert_current_mid_from_hdr()` error paths are concurrency-sensitive.
  - Signature code assumes precise `rq_iov` layout, especially around RFC1002 length handling.
- Study notes: read this after `smb2pdu.c` to understand how a constructed SMB becomes a tracked, signed, replayable transport request.

## `sources/bpf-next/fs/smb/client/smbdirect.c`
- Purpose: SMBDirect/RDMA transport adapter for the CIFS client, including connection setup, reconnect, negotiated parameter handling, send/recv, and memory registration for RDMA read/write offload.
- Important symbols/configuration:
  - Global module-tunable transport defaults: `smbd_receive_credit_max`, `smbd_send_credit_target`, `smbd_max_send_size`, `smbd_max_fragmented_recv_size`, `smbd_max_receive_size`, `smbd_keep_alive_interval`, `smbd_max_frmr_depth`, `rdma_readwrite_threshold`.
  - Ports: tries `SMBD_PORT` 5445 first, then `SMB_PORT` 445 with device-family restrictions.
  - Logging control via module params `smbd_logging_class` and `smbd_logging_level`.
  - Connection lifecycle: `_smbd_get_connection()`, `smbd_get_connection()`, `smbd_reconnect()`, `smbd_destroy()`.
  - Data plane: `smbd_recv()`, `smbd_send()`, `smbd_post_send_full_iter()`.
  - MR helpers: `smbd_register_mr()`, `smbd_mr_fill_buffer_descriptor()`, `smbd_deregister_mr()`.
- Dependencies:
  - Depends on the generic kernel `smbdirect` socket API (`linux/smbdirect.h`).
  - Upper-layer SMB request shape comes from `struct smb_rqst` and `smb_rqst_len()` from SMB2 transport code.
- Integration role: used by SMB2 read/write code when `CONFIG_CIFS_SMB_DIRECT` is enabled and policy checks allow RDMA offload. It supplies the alternate transport and MR management behind `smb3_use_rdma_offload()`.
- Risks:
  - Transport limits and negotiated sizes directly constrain payload fragmentation and can reject oversized requests.
  - Error handling combines batch-send failures and later pending-send drain failures; upper layers must treat `-EAGAIN` carefully.
  - Reconnect destroys and recreates transport state wholesale.
- Study notes: pair this with the `CONFIG_CIFS_SMB_DIRECT` branches in `smb2pdu.c`; that is where the RDMA descriptors and MR lifetime rules are consumed.

## `sources/bpf-next/fs/smb/client/smbdirect.h`
- Purpose: conditional public interface for SMBDirect support.
- Important symbols/configuration:
  - `cifs_rdma_enabled(server)` macro exposes whether RDMA is active.
  - Declares tunables and the thin `struct smbd_connection { struct smbdirect_socket *socket; }`.
  - Exposes connection/send/recv/MR APIs and `smbd_debug_proc_show()`.
  - Under `#else`, provides stubbed no-op/error-return versions when `CONFIG_CIFS_SMB_DIRECT` is disabled.
- Dependencies: includes `cifsglob.h` and `linux/smbdirect.h` only in the enabled path.
- Integration role: isolates callers from build-time SMBDirect availability; `smb2pdu.c` can compile the same call sites with either real or stub behavior.
- Risks:
  - Stub API returns generic failure values (`NULL`, `-1`), so callers must always gate or handle disabled builds safely.
- Study notes: the header mostly documents the contract surface; behavior lives in `smbdirect.c` and in call sites guarded by `CONFIG_CIFS_SMB_DIRECT`.

## `sources/bpf-next/fs/smb/client/smbencrypt.c`
- Purpose: legacy SMB authentication helper code for computing NT password MD4 hashes.
- Important symbols/configuration:
  - `mdfour()` wraps CIFS MD4 init/update/final helpers.
  - `E_md4hash()` converts a password to UTF-16 via `cifs_strtoUTF16()` and hashes it into the 16-byte NT hash output buffer.
  - Clears the UTF-16 password buffer with `memzero_explicit()`.
- Dependencies:
  - `../common/md4.h` plus CIFS Unicode helpers.
  - `struct nls_table` controls password encoding before UTF-16 conversion.
- Integration role: supplies authentication key material used by older NTLM-style flows; visible SMB2 session code uses NTLMSSP, and this file likely supports that broader auth stack indirectly.
- Risks:
  - Cryptographically old primitive by design; correctness depends on exact UTF-16 conversion and password length cap of 128 chars.
  - Sensitive material handling is only partially visible here; caller-side lifecycle still matters.
- Study notes: small file, straightforward. The main thing to retain is that SMB auth still needs exact on-wire/legacy-compatible hashing behavior.

## `sources/bpf-next/fs/smb/client/smberr.h`
- Purpose: DOS/SMB error-class and error-code definitions plus the `smb_to_posix_error` mapping record type.
- Important symbols/configuration:
  - Error classes: `SUCCESS`, `ERRDOS`, `ERRSRV`, `ERRHRD`, `ERRCMD`.
  - Large catalog of classic SMB error constants annotated with intended Linux errno mappings in comments.
  - Includes internal pseudo-errors used for passthrough from NT status to POSIX (`ERRsymlink`, `ErrTooManyLinks`).
- Dependencies: none beyond basic integer types; this is a shared constants header.
- Integration role: input data for error translation logic such as `map_smb2_to_linux_error()` declared in `smb2proto.h`.
- Risks:
  - Comments carry semantic mapping intent; changing numeric values or errno expectations would affect error translation behavior.
  - Mixes wire-visible and internal-only codes, so consumers must distinguish them correctly.
- Study notes: useful as a reference when reading SMB2 status/error mapping paths, but the actual translation tables/functions are outside the provided subset.

## `sources/bpf-next/fs/smb/client/trace.c`
- Purpose: tracepoint instantiation unit.
- Important symbols/configuration:
  - Defines `CREATE_TRACE_POINTS` before including `trace.h`, which causes the actual tracepoint definitions to be emitted here.
  - Includes `cifsglob.h` and `cifs_spnego.h` only to satisfy tracepoint type dependencies.
- Dependencies: `trace.h` is the real source of tracepoint declarations; this file is just the one translation unit that materializes them.
- Integration role: required build glue for the many `trace_smb3_*` calls visible in `smb2pdu.c`, `smb2transport.c`, and `smbdirect.c`.
- Risks:
  - Minimal logic, but trace header dependency drift can break compilation here.
- Study notes: no runtime behavior to analyze; treat it as the tracepoint anchor file.
