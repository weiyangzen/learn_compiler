## `sources/bpf-next/fs/nfs/nfs4xdr.c`
Purpose: client-side XDR marshaling/unmarshaling for NFSv4 COMPOUND RPCs. This file is the protocol glue between in-kernel NFS request structs and on-the-wire NFSv4/NFSv4.1/NFSv4.2 encodings, including pNFS, sessions, ACLs, security labels, and layout operations.

Important symbols/configuration:
- The large `*_maxsz` macro set computes per-op encode/decode word budgets and compound budgets such as `NFS4_enc_open_sz`; these feed `rpc_procinfo.p_arglen/.p_replen` and reply-page sizing.
- `struct compound_hdr` tracks COMPOUND status, op count, tag, expected reply words, and minor version.
- Core encode helpers: `encode_compound_hdr`, `encode_op_hdr`, `encode_nops`, `encode_attrs`, `encode_sequence`, plus many per-op encoders like `encode_open`, `encode_layoutget`, `encode_create_session`.
- Core decode helpers: `decode_compound_hdr`, `decode_op_hdr`, attribute decoders (`decode_attr_*`), and per-op decoders like `decode_open`, `decode_read`, `decode_layoutget`.
- `nfs41_maxwrite_overhead`, `nfs41_maxread_overhead`, `nfs41_maxgetdevinfo_overhead` expose transport overhead calculations; `nfs41_maxgetdevinfo_overhead` is exported.
- `nfs4_procedures[]` and `nfs_version4` register the operation table. `PROC40/41/42` gate entries by `CONFIG_NFS_V4_0` and `CONFIG_NFS_V4_2`; `#include "nfs42xdr.c"` pulls v4.2 support inline.

Dependencies/integration role:
- Depends heavily on SunRPC XDR primitives (`xdr_stream_*`, `xdr_inline_decode`, `xdr_read_pages`, `rpc_prepare_reply_pages`) and NFS internal/session/pNFS headers (`nfs4session.h`, `pnfs.h`, `internal.h`).
- Integrates with seqid/session slot machinery: many encode/decode paths increment seqids or validate returned `sessionid`, `slotid`, and `seq_nr`.
- Integrates with idmapping (`nfs_map_uid_to_name`, `nfs_map_name_to_uid`), security labels, ACL transport, and page-backed bulk data for READ/WRITE/READDIR/LAYOUTGET/GETDEVICEINFO.

Risks:
- Correctness depends on exact XDR length accounting; macro mis-sizing or `hdr.replen` drift can break reply page preparation or truncate variable-length payloads.
- Several encode paths use `BUG()`/`BUG_ON()` or `WARN_ON_ONCE`, so malformed internal state can crash or at least hard-fail instead of degrading gracefully.
- Attribute decode is strict about bitmap ordering and attribute lengths; unexpected server output often becomes `-EIO`/`-EREMOTEIO`.
- Some decoders intentionally ignore extra server data after first relevant item, e.g. multiple pNFS layout types or multiple `LAYOUTGET` entries.
- There are visible legacy edges/typos in comments and logging; this is protocol-critical code with high maintenance burden.

Study notes:
- Read it in layers: helpers, per-op encode/decode, then top-level `nfs4_xdr_enc_*` / `nfs4_xdr_dec_*`, then `nfs4_procedures[]`.
- Track one representative flow end-to-end, such as OPEN or READDIR, to understand how compound sequencing, filehandles, attributes, and reply pages fit together.
- For attribute handling, focus on `encode_attrs`, `decode_getfattr_attrs`, and `verify_attr_len`; they centralize most metadata complexity.
- For NFSv4.1 sessions/pNFS, focus on `encode/decode_sequence`, `encode/decode_create_session`, `encode/decode_layout*`, and `encode/decode_getdeviceinfo`.

## `sources/bpf-next/fs/nfs/nfsroot.c`
Purpose: prepares the device string and mount options needed to mount the root filesystem over NFS during early boot, using kernel command line values plus IP autoconfiguration/DHCP state.

Important symbols/configuration:
- Default path and options are defined by `NFS_ROOT` and `NFS_DEF_OPTIONS`; protocol version default depends on `CONFIG_NFS_V2`/`CONFIG_NFS_V3`, otherwise NFSv4.
- Boot-time state lives in `__initdata` buffers: `nfs_root_parms`, `nfs_root_options`, `servaddr`, `nfs_export_path`, `nfs_root_device`.
- `__setup("nfsroot=", nfs_root_setup)` parses `nfsroot=[<server-ip>:]<root-dir>[,<nfs-options>]`; `nfsrootdebug` toggles debug flags under `NFS_DEBUG`.
- Parsing/build helpers: `root_nfs_copy`, `root_nfs_cat`, `root_nfs_parse_options`, `root_nfs_data`.
- Public entrypoint `nfs_root_data()` validates `root_server_addr`, finalizes strings, and returns pointers for the mount code.

Dependencies/integration role:
- Depends on IP autoconfig globals from `net/ipconfig.h` such as `root_server_addr`, `root_server_path`, and on `root_nfs_parse_addr()` from NFS internals.
- Uses `utsname()->nodename` as the `%s` substitution source for export paths, relying on prior IP/hostname setup by ipconfig.
- Sets `ROOT_DEV = Root_NFS`, so this hooks into the generic root mount path rather than issuing mounts directly.

Risks:
- Fixed-size early-boot buffers mean option/device strings can overflow logical limits; code handles this by truncation or returning `-1`, but behavior depends on command-line size and DHCP data.
- Mandatory `"nolock,addr=%pI4"` options are appended last to override earlier options; that is deliberate but easy to overlook when debugging mount failures.
- `sprintf(nfs_root_parms, NFS_ROOT, line)` treats the user token as a format substitution only because `NFS_ROOT` is the format string; safe here, but worth noticing.
- Behavior is tightly coupled to boot ordering: no valid `servaddr` or no IP-configured `nodename` means NFS root setup fails.

Study notes:
- The core flow is `nfs_root_setup()` at boot parameter parse time, then `nfs_root_data()` later once DHCP/IP info exists.
- `root_server_path` from DHCP option 17 and `nfsroot=` cmdline are merged, with cmdline able to override/extend earlier data.
- This file is early-boot policy/config assembly, not the NFS protocol mount implementation itself.

## `sources/bpf-next/fs/nfs/nfstrace.c`
Purpose: instantiates and exports NFS tracepoints declared in `nfstrace.h`.

Important symbols/configuration:
- `#define CREATE_TRACE_POINTS` before including `nfstrace.h` causes the tracepoint definitions to be emitted here.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(...)` exports `nfs_fsync_enter`, `nfs_fsync_exit`, `nfs_xdr_status`, and `nfs_xdr_bad_filehandle` for GPL modules.

Dependencies/integration role:
- Minimal wrapper around the generated tracepoint infrastructure; depends on `nfstrace.h` and NFS/internal headers for event declarations and types.
- Supports observability for the NFS client, especially XDR/protocol diagnostics referenced from `nfs4xdr.c` via `trace_nfs4_xdr_status` and `trace_nfs4_xdr_bad_operation`/`bad_filehandle`.

Risks:
- Little local logic; main risk is ABI/trace schema drift if event declarations in `nfstrace.h` change.
- Because tracepoints are exported, changes can affect external tracing or GPL modules that subscribe to them.

Study notes:
- This file is intentionally tiny; the real content is in `nfstrace.h`.
- Its presence shows tracepoints are treated as part of the NFS client’s diagnostic surface, not just internal debug helpers.
