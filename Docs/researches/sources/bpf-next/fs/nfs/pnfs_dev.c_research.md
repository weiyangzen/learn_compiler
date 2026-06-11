# Research: sources/bpf-next/fs/nfs/pnfs_dev.c

Source group: `group-003615-57455bf23ef0`
Grouped report: `Docs/researches/groups/group-003615-57455bf23ef0_research.md`

## `sources/bpf-next/fs/nfs/pnfs_dev.c`
- Purpose: pNFS device management layer. It caches deviceid descriptors globally, fetches/decode device info from the server on cache misses, tracks temporary/permanent device invalidation, and manages shared data-server connection objects plus DS address decoding.
- Important symbols/configuration: global hash cache `nfs4_deviceid_cache` protected by `nfs4_deviceid_lock`; lookup/fetch paths `nfs4_find_get_deviceid`, `nfs4_get_device_info`, `nfs4_delete_deviceid`, `nfs4_put_deviceid_node`; invalidation helpers `nfs4_mark_deviceid_available`, `nfs4_mark_deviceid_unavailable`, `nfs4_test_deviceid_unavailable`, `nfs4_deviceid_purge_client`, `nfs4_deviceid_mark_client_invalid`; DS cache and connection logic `nfs4_pnfs_ds_add`, `nfs4_pnfs_ds_put`, `nfs4_pnfs_ds_connect`; address parsing `nfs4_decode_mp_ds_addr`.
- Dependencies: NFSv4 session and RPC transport code via `nfs4session.h`, `rpc_pton`, `rpc_clnt_add_xprt`, `nfs4_set_ds_client`, session trunking hooks, and optional v3 DS connector loaded through `symbol_request(nfs3_set_ds_client)`; tracing through `nfs4trace.h`.
- Integration role: layout drivers and pNFS layout processing use this layer to translate deviceids into reusable DS endpoints. It is the control/data-plane handoff point between layout metadata and actual network clients for DS traffic.
- Risks: global shared caches plus RCU/refcounting make lifetime bugs possible; DS connection setup has protocol/version branching and conditional TLS/trunking behavior; `nocache` deviceids get special refcount/delete semantics; address decoding is strict and malformed server replies will fail parsing.
- Study notes: separate the two caches mentally: deviceid cache keyed by `(layoutdriver, client, deviceid)`, and per-net namespace data-server cache keyed by address sets. `nfs4_pnfs_ds_connect` is the entry point for turning cached DS metadata into live clients.
