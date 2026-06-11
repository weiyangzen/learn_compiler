# Research: sources/bpf-next/fs/nfs/nfs40client.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs40client.c`
Implements NFSv4.0 client initialization, callback-pathdown recovery, and server trunking discovery based on `SETCLIENTID/SETCLIENTID_CONFIRM`. Key symbols are `nfs40_init_client()`, `nfs40_shutdown_client()`, `nfs40_handle_cb_pathdown()`, `nfs4_schedule_path_down_recovery()`, `nfs40_walk_client_list()`, `nfs40_discover_server_trunking()`, plus helper `nfs4_swap_callback_idents()`. Dependencies include per-net callback-ID management (`nfs_net` / `cb_ident_idr`), slot-table setup, delegation expiry, and NFSv4 clientid RPCs. Integration role: v4.0-specific client-state lifecycle and multi-address server deduplication/reuse. Risks/study notes: callback ident swapping mutates shared IDR state under lock; trunking discovery assumes the new client is last on the client list; verifier equality is used as a server-identity discriminator and false positives are explicitly considered.
