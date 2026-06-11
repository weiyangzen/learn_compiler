## `sources/bpf-next/fs/smb/client/trace.h`
- Purpose: defines the CIFS/SMB client tracepoint surface using the kernel tracepoint DSL. It centralizes event classes and concrete events for I/O, locking, opens, compound ops, credits, reconnects, leases, auth, and protocol/error diagnostics.
- Important symbols/configuration: `TRACE_SYSTEM cifs`; enum families built via macro tables (`smb_eio_traces`, `smb3_rw_credits_traces`, `smb3_tcon_ref_traces`); `TRACE_DEFINE_ENUM` exports enum values to userspace; many `DECLARE_EVENT_CLASS` + `DEFINE_EVENT` pairs reduce duplication. `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace` enable trace codegen through `<trace/define_trace.h>`.
- Dependencies: kernel tracing headers plus SMB client types referenced in payloads (`TCP_Server_Info`, `cifs_ses`, sockaddr storage, lease/session/tree/file identifiers). It also depends on protocol constants such as `CIFS_SPNEGO_UPCALL_VERSION` and auth/upcall enums.
- Integration role: all runtime tracing in the SMB client can use these generated `trace_smb3_*`/`trace_cifs_*` hooks. `transport.c` visibly consumes `trace_smb3_slow_rsp`, `trace_smb3_partial_send_reconnect`, and credit-related events.
- Risks: trace ABI is effectively user-visible once tools/scripts depend on it, so field order/format strings matter. There are visible formatting inconsistencies worth checking: `smb_eio_trace_tx_too_long` maps to string `"sr_too_long"`, and both copy-range `TP_printk` formats print `target_fid` where the label says `source fid`, which looks like a trace-only correctness bug.
- Study notes: the file is a good map of subsystem behavior. The enum-backed symbolic tracepoints (`smb3_eio`, `smb3_rw_credits`, `smb3_tcon_ref`) are especially useful because they compress many call sites into structured reason codes.

## `sources/bpf-next/fs/smb/client/transport.c`
- Purpose: implements core transport-side request sending, credit waiting/accounting, MID lifecycle management, synchronous/async send-receive paths, channel selection, and read-response data handling.
- Important symbols/configuration: MID helpers (`cifs_wake_up_task`, `__release_mid`, `delete_mid`, `cifs_sync_mid_result`); send path (`smb_send_kvec`, `smb_rqst_len`, `__smb_send_rqst`, `smb_send_rqst`); credit flow (`wait_for_free_credits`, `wait_for_compound_request`, `wait_for_free_request`); high-level APIs (`cifs_call_async`, `compound_send_recv`, `cifs_send_recv`); read path helpers (`cifs_discard_remaining_data`, `cifs_readv_receive`).
- Dependencies: heavy use of `TCP_Server_Info` ops table callbacks (`setup_request`, `setup_async_request`, `check_receive`, `get_credits`, `get_credits_field`, `init_transform_rq`, `handle_cancelled_mid`, `map_error`, `read_data_offset`, `read_data_length`, etc.), socket APIs, wait queues, spinlocks, mempool MID allocation, and optional RDMA/compression/encryption paths.
- Integration role: this is the execution backbone between higher-level SMB operations and the network stack. It enforces RFC1002 framing, serializes request signing/sending under `cifs_server_lock`, manages reconnect behavior on partial send, and turns protocol responses into buffers/callbacks/MID states for upper layers.
- Risks: concurrency is the dominant risk area: MID queue ownership, cancellation races, partial sends, reconnect-instance validation, and credit accounting all cross lock domains. The code explicitly tolerates some unlocked reads (`cifs_pick_channel` on `in_flight`) for performance. `cifs_wait_mtu_credits()` is currently a stub that always returns success and no credits consumed, so its real semantics must be implemented elsewhere or are intentionally bypassed in this subset.
- Study notes: follow the send path in order: reserve credits -> `setup_request`/MID creation -> `smb_send_rqst` -> wait -> `cifs_sync_mid_result` -> `check_receive`. For read I/O, `cifs_readv_receive()` is the main parser and shows how short/malformed responses are converted into `smb_eio_trace_*` diagnostics.

## `sources/bpf-next/fs/smb/client/unc.c`
- Purpose: small UNC path parsing helpers that split `\\server\share\...` strings into hostname and sharename components.
- Important symbols/configuration: `extract_hostname()` strips leading backslashes, validates presence of a separator, allocates and returns the server part; `extract_sharename()` skips the initial `\\server\` prefix and `kstrdup`s the remaining share/path tail.
- Dependencies: kernel string helpers and slab allocation; exported behavior relies on callers freeing returned buffers and handling `ERR_PTR` failures.
- Integration role: utility code for mount/session setup or path normalization layers that need server/share extraction from UNC-style names.
- Risks: parsing is intentionally simple and assumes backslash delimiters only. `extract_sharename()` assumes the UNC starts with two backslashes and does less validation than `extract_hostname()`, so malformed inputs depend on the caller not passing garbage.
- Study notes: return convention is kernel-style pointer-or-error, not `NULL` on failure.

## `sources/bpf-next/fs/smb/client/winucase.c`
- Purpose: implements Windows-compatible Unicode uppercasing through static lookup tables derived from Microsoft’s case-mapping data.
- Important symbols/configuration: many `t2_xx[256]` second-level tables, a sparse `toplevel[256]` indexed by the high byte, and `cifs_toupper()` which does a two-stage lookup and falls back to the input code point when no mapping exists.
- Dependencies: only `linux/nls.h` is included here; the implementation is self-contained data + lookup logic.
- Integration role: provides SMB/Windows semantics for case-insensitive pathname handling and comparisons, instead of relying on generic libc/kernel Unicode rules.
- Risks: the mapping is a static snapshot of Windows case tables, so behavior only matches the encoded dataset, not any newer Windows revisions. Characters outside populated ranges or without mappings are returned unchanged by design.
- Study notes: the two-level table keeps lookup O(1) while avoiding a full dense 64K table. The visible implementation is straightforward once you see `idx = high byte -> table -> low byte`.

## `sources/bpf-next/fs/smb/client/xattr.c`
- Purpose: implements CIFS/SMB client extended attribute get/set/list handling, including pseudo-xattrs for DOS attributes and creation time plus security descriptor/ACL xattrs.
- Important symbols/configuration: pseudo-xattr names like `system.cifs_acl`, `system.smb3_ntsd_full`, `user.cifs.dosattrib`, `user.smb3.creationtime`; internal handler flag enum; handler table `cifs_xattr_handlers[]`; helpers `cifs_attrib_set/get`, `cifs_creation_time_set/get`, `cifs_xattr_set/get`, `cifs_listxattr`.
- Dependencies: VFS xattr handler API, CIFS mount/tcon/session plumbing, path builders (`alloc_dentry_path`, `build_path_from_dentry`), XID allocation, and server ops callbacks (`set_file_info`, `set_EA`, `query_all_EAs`, `set_acl`, `get_acl`).
- Integration role: bridges Linux xattr syscalls to SMB server capabilities and SMB-specific metadata. It also exposes compatibility aliases using `smb3.*` names while still wiring them to the same backend behavior as legacy `cifs.*` names.
- Risks: behavior varies strongly by mount flags and server op availability; unsupported paths return `-EOPNOTSUPP`. The attribute/time setters directly cast `value` to `__u32 *`/`__u64 *`, so they assume acceptable alignment for the architecture. Security descriptor handlers copy opaque blobs and depend on correct `aclflags` selection.
- Study notes: the file separates pseudo-xattrs from server-backed EAs. For security descriptors, `handler->flags` determines which `SECINFO`/`CIFS_ACL_*` bits are requested or set.

## `sources/bpf-next/fs/smb/common/Makefile`
- Purpose: build glue for SMB code shared between client and server.
- Important symbols/configuration: `obj-$(CONFIG_SMBFS) += cifs_md4.o`.
- Dependencies: kernel Kbuild and `CONFIG_SMBFS`.
- Integration role: only `cifs_md4.o` from this subset is built from `fs/smb/common`, and only when `CONFIG_SMBFS` is enabled.
- Risks: the shared/common area is minimal here; anything expecting `cifs_md4` without `CONFIG_SMBFS` would need another provider.
- Study notes: this file shows `cifs_md4` is treated as common infrastructure, not client-only code.

## `sources/bpf-next/fs/smb/common/cifs_md4.c`
- Purpose: standalone MD4 implementation exported for SMB-related consumers.
- Important symbols/configuration: core round helpers `F/G/H`, `ROUND1/2/3`, block transform `md4_transform()`, context/block endian adapter `md4_transform_helper()`, public API `cifs_md4_init`, `cifs_md4_update`, `cifs_md4_final`, and `EXPORT_SYMBOL_GPL` on all three entry points.
- Dependencies: `md4.h`, kernel endian conversion helpers (`le32_to_cpu_array`, `cpu_to_le32_array`), module metadata, and standard kernel memory/string APIs.
- Integration role: supplies legacy MD4 hashing for SMBFS/CIFS authentication or protocol compatibility code that cannot use a generic crypto transform directly.
- Risks: MD4 is cryptographically obsolete; this is strictly compatibility code. Endianness handling is subtle but intentional: block data copied from the wire/string stream is converted from little-endian before transform, while the final length words are written in host form and only the first 14 words are converted before the last transform.
- Study notes: `byte_count` is tracked in bytes, padding is added in `final`, and the state is zeroed after digest emission.

## `sources/bpf-next/fs/smb/common/fscc.h`
- Purpose: declares packed wire-layout structs and constants for MS-FSCC filesystem control, reparse point, file info, filesystem info, and POSIX extension payloads.
- Important symbols/configuration: reparse buffers (`reparse_*` structs), duplicate extents structs, integrity/query region structs, `FILE_BASIC_INFO`, directory info structs, rename/link info with `__struct_group`, filesystem attribute/device/size structs, notify records, and many protocol flags such as `FILE_ATTRIBUTE_*`, `FS_*_INFORMATION`, `OWNER_SECINFO`, `DACL_SECINFO`.
- Dependencies: kernel fixed-width/endian types and helper macros like `DECLARE_FLEX_ARRAY`, `static_assert`, `offsetof`, `__struct_group`.
- Integration role: shared ABI header for any code serializing/deserializing SMB filesystem-class payloads. The comments tie most structs back to exact MS-FSCC sections, making this a protocol contract file.
- Risks: these are binary layouts, so packing, field widths, and endianness are critical. Several fields are explicitly documented as opaque endianness (`PersistentFileHandle`, `VolatileFileHandle`), which is easy to misuse if treated as normal integers.
- Study notes: the `static_assert` checks on rename/link headers are there to ensure new fields stay inside the grouped fixed header and do not silently break flex-array offsets.

## `sources/bpf-next/fs/smb/common/md4.h`
- Purpose: public header for the common MD4 implementation.
- Important symbols/configuration: digest/block/hash size constants; `struct md4_ctx` with `hash`, `block`, and `byte_count`; prototypes for `cifs_md4_init`, `cifs_md4_update`, `cifs_md4_final`.
- Dependencies: `linux/types.h`.
- Integration role: shared API contract between `cifs_md4.c` and its consumers in SMB code.
- Risks: the header comment incorrectly says “Common values for ARC4 Cipher Algorithm”, which is a documentation bug and easy source of confusion when navigating the codebase.
- Study notes: `md4_ctx` stores a full 64-byte work block as 16 `u32`s, matching the implementation’s transform logic.

## `sources/bpf-next/fs/smb/common/smb1pdu.h`
- Purpose: declares SMB1/CIFS wire headers and the SMB1 negotiate request format.
- Important symbols/configuration: `SMB1_PROTO_NUMBER`, packed `struct smb_hdr`, and `SMB_NEGOTIATE_REQ`.
- Dependencies: kernel integer/endian types; no local includes are shown here, so it expects includers to bring in the needed definitions/macros.
- Integration role: provides legacy SMB1 PDU layout definitions for request construction and response parsing.
- Risks: field endianness is mixed and matches the on-wire format, so callers must respect the specific `__le16`/`__le32` annotations instead of assuming native order. Being packed ABI structs, any layout drift is protocol-breaking.
- Study notes: `smb_hdr` includes both DOS-style split error fields and unified `CifsError` via a union, reflecting SMB1’s older status encoding.

## `sources/bpf-next/fs/smb/common/smb2pdu.h`
- Purpose: central SMB2/SMB3 protocol definition header containing command IDs, wire structs, constants, flags, negotiate contexts, create contexts, IOCTL payloads, read/write/query/set/notify/lock structs, lease/oplock structs, and access-right masks.
- Important symbols/configuration: host-endian vs little-endian command constants (`SMB2_*_HE` and `SMB2_*`); base headers (`smb2_hdr`, `smb3_hdr_req`, `smb2_transform_hdr`, compression headers); negotiate context structs for preauth, encryption, compression, transport, RDMA, signing, POSIX; request/response structs for tree connect, session setup, create, close, read, write, flush, lock, echo, query directory, ioctl, query/set info, notify; create context payloads for durable handles, leases, app instance IDs; large access/share/create flag sets.
- Dependencies: `linux/types.h`, `linux/build_bug.h`, and helper macros such as `DECLARE_FLEX_ARRAY`, `static_assert`, `offsetof`, `struct_group_attr`, `__struct_group`.
- Integration role: this is the primary SMB2/3 wire ABI contract for the client stack. Most client code will include it directly or indirectly to build PDUs, parse responses, and reason about capabilities and negotiated dialect features.
- Risks: the file is dense and protocol-sensitive. Padding/alignment is a recurring concern, and comments explicitly note that some servers require 8-byte padding for negotiate/create contexts. Many fields are opaque handles or endian-encoded values, so treating them as normal CPU-endian scalars is a common bug class.
- Study notes: the header is organized by protocol area and mirrors spec terminology closely, even when that diverges from normal kernel naming style. A useful reading strategy is to start with `smb2_hdr`, then negotiation, then the individual command families actually used by the transport and higher-level file-operation paths.
