# Research: sources/bpf-next/fs/nfs/callback.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/callback.c`
- Purpose: sets up and tears down the NFSv4 callback RPC service, including per-minor-version service instances, per-net transports, backchannel hookup, and request authentication policy.
- Important symbols: `nfs_callback_up()` / `nfs_callback_down()` are the public lifecycle entry points; `nfs_callback_create_svc()` creates the `svc_serv`; `nfs_callback_up_net()` binds transports; `check_gss_callback_principal()` validates v4.0 GSS principals.
- Dependencies: SUNRPC service APIs, backchannel transport support (`bc_xprt.h`), per-net NFS state, and the callback XDR/service definitions declared in `callback.h`.
- Integration role: this is the server-side listener for NFSv4 callbacks delivered from the remote NFS server to the Linux client.
- Risks: service instances are global per minor version while user accounting is split across global `users` and per-net `cb_users[]`, so lifecycle correctness depends on careful pairing; authentication intentionally rejects most non-NULL auth except specific v4.0 cases and all v4.1+ GSS backchannel use.
- Study notes: v4.0 uses real listener sockets (`svc_xprt_create` for IPv4/IPv6), while v4.1+ may instead attach `svc_serv` to the session backchannel via `xprt->bc_serv`.
