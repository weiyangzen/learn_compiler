# Research: sources/bpf-next/net/sunrpc/netns.h

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/netns.h`
- Purpose: per-network-namespace state definition for SUNRPC.
- Important symbols: `struct sunrpc_net` fields for proc entries, cache pointers (`ip_map_cache`, `unix_gid_cache`, `rsc_cache`, `rsi_cache`), pipefs/gssd/gss-proxy state, client registry, rpcbind state, and proc toggles like `use_gssp_proc`.
- Dependencies: net namespace infrastructure and forward declarations for cache types.
- Integration role: shared glue object that lets subsystems like GSS auth, cache registration, pipefs, and client management keep per-netns state without globals.
- Risks: many subsystems depend on correct initialization and teardown ordering of this struct’s members; the header alone shows a broad ownership surface.
- Study notes: when tracing cross-file interactions, `sunrpc_net` is the main rendezvous object for “global within a netns” SUNRPC state.
