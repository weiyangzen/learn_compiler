# Research: sources/bpf-next/fs/nfsd/xdr4.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/xdr4.h`
Purpose: full server-side type system and helper layer for NFSv4.x compounds, including inline XDR encoders, compound state tracking, per-op unions, session/stateid structures, layout/copy/offload operations, and operation descriptor plumbing.

Important symbols/configuration: inline encoders `nfsd4_encode_bool/uint32_t/uint64_t/opaque_*`; compound coordination types `nfsd4_compound_state`, `nfsd4_compoundargs`, `nfsd4_compoundres`; per-op structs for classic v4 ops (`open`, `read`, `write`, `readdir`, `setattr`, `rename`, etc.), v4.1 session ops (`sequence`, `create_session`, `exchange_id`, etc.), and v4.2 ops (`allocate`, `clone`, `copy`, `seek`, xattrs). `struct nfsd4_operation` and `enum nfsd4_op_flags` define the dispatch/behavior model for compound execution.

Dependencies/integration: includes `state.h` and `nfsd.h`, and its structures are referenced by tracing and VFS helpers. `struct nfsd4_copy` is tightly coupled with the VFS copy/clone code and callback/offload machinery. Compound state carries current/saved filehandles and stateids, so almost all NFSv4 server logic flows through these types.

Risks: this is protocol-critical state. The compound state machine depends on correct flag handling (`CURRENT_STATE_ID_FLAG`, `SAVED_STATE_ID_FLAG`, op flags like `OP_MODIFIES_SOMETHING` and `OP_CLEAR_STATEID`), and mistakes here would affect replay, caching, session EOS, or response sizing. Many structs contain pointers to transient buffers, ACLs, labels, files, and state objects, so ownership is nontrivial. Inline encoders directly reserve XDR space and must preserve alignment/padding rules.

Study notes: read top-down as layers: primitive encoders, compound state, per-op payloads, session/layout/copy extensions, then op-dispatch metadata. The `union nfsd4_op_u` is the central map of protocol surface area.
