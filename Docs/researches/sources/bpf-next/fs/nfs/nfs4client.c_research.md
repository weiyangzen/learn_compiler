# Research: sources/bpf-next/fs/nfs/nfs4client.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4client.c`
Purpose: NFSv4 client object lifecycle and transport/session setup, including callback identifiers, DS client management for pNFS, session trunking checks, server creation, referral server creation, and server migration/update.

Important symbols/configuration:
- `nfs4_alloc_client`, `nfs4_init_client`, `nfs41_init_client`, `nfs41_shutdown_client`, `nfs4_free_client` manage client lifetime.
- DS helpers: `nfs4_find_or_create_ds_client`, `nfs4_set_ds_client`, `nfs4_shutdown_ds_clients`.
- Callback lookup helpers: `nfs_get_cb_ident_idr`, `nfs4_find_client_ident`, `nfs4_find_client_sessionid`.
- Session/client matching and trunking: `nfs4_match_client`, `nfs41_walk_client_list`, `nfs4_detect_session_trunking`, `nfs4_add_trunk`.
- Server setup: `nfs4_create_server`, `nfs4_create_referral_server`, `nfs4_update_server`, `nfs4_server_common_setup`.
- Negotiated xattr sizing: `nfs4_session_limit_xasize` subtracts `nfs42_max*overhead` from session limits.

Dependencies:
- NFSv4 session/callback/idmap/pNFS infrastructure.
- RPC client/transport creation and switching.
- `nfs4_fs.h` minor-version ops table and xattr overhead exports.

Integration role: this is the construction and reconfiguration layer beneath higher-level NFSv4 operations. It determines negotiated capabilities, callback readiness, DS transport availability, and xattr size limits that later operations rely on.

Risks:
- Many lifetime transitions are stateful and multi-step; partial initialization and error unwinding must stay aligned.
- Trunking and client matching are correctness-sensitive because they decide when two transports share client identity/session semantics.
- DS client auth flavor cloning must stay consistent with the MDS auth flavor.

Study notes: the server-setup path is `nfs4_create_server` -> `nfs4_init_server` -> `nfs4_set_client` -> `nfs4_server_common_setup`. For v4.2 xattrs, `nfs4_session_limit_xasize` is the key cross-file hook.
