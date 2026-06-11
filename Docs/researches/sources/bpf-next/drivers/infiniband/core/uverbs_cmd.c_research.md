# Research: sources/bpf-next/drivers/infiniband/core/uverbs_cmd.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_cmd.c`
Purpose: large legacy/write-path implementation for userspace verbs commands. It parses UAPI requests, resolves uobjects, invokes driver ops, manages responses/compat sizing, and defines the write-command ABI table.

Important symbols/configuration:
- Request/response plumbing: `uverbs_request()`, `uverbs_response()`, `uverbs_response_length()`, and `uverbs_req_iter` for flex-array parsing.
- Context setup: `ib_alloc_ucontext()`, `ib_init_ucontext()`, `ib_uverbs_get_context()`.
- Major command handlers visible here: PD/MR/MW/CQ/QP/AH/SRQ/XRCD/WQ/RWQ indirection table/flow creation, query, modify, destroy, post send/recv, multicast attach/detach.
- Flow parsing: `kern_spec_to_ib_spec_*`, `ib_uverbs_kern_spec_to_ib_spec_filter()`, `flow_resources_alloc()`.
- ABI declaration layer: `UAPI_DEF_*` macros and `uverbs_def_write_intf[]`, which binds command numbers to handler functions, struct sizes, response presence, udata presence, and required device ops.

Dependencies:
- Heavy use of uobject helpers (`uobj_alloc`, `uobj_get_*`, `uobj_perform_destroy`, `rdma_lookup_put_uobject`, `rdma_alloc_commit_uobject`) and device ops tables.
- RDMA core object creators/query/modify APIs and capability checks (`rdma_uattrs_has_raw_cap`, `ib_check_mr_access`, `ib_query_port`, etc.).
- `uverbs.h` types and event wrappers.

Integration role:
- This is the concrete ABI executor for classic `write()`/`write_ex()` verbs commands.
- It mediates between user buffers and per-device driver ops while preserving stable struct-extension semantics through truncation/zero-fill and `response_length`.
- `uverbs_def_write_intf[]` is effectively the command manifest for the legacy interface.

Risks:
- This file mixes ABI parsing, lifetime management, and hardware object creation; error unwinds are dense and easy to destabilize.
- Many handlers depend on reserved/comp_mask validation for forward compatibility; accepting garbage here can freeze bad ABI.
- Posting WQEs (`ib_uverbs_post_send`, `ib_uverbs_unmarshall_recv`) is especially sensitive to bounds, overflow, and object-reference leaks.
- XRCD sharing via inode-keyed RB tree is subtle and must stay synchronized with destroy semantics.
- Flow-spec parsing has strict size/alignment rules and protocol-specific field limits (IPv6 flow label, VXLAN tunnel ID).

Study notes:
- For ABI research, start with `uverbs_def_write_intf[]`; it tells you which commands exist, their struct contracts, and required driver hooks.
- For object lifetime patterns, compare `alloc/create` handlers with corresponding `destroy` handlers; most follow the same `uobj_alloc -> driver op -> finalize` model.
- `uverbs_req_iter` is the pattern to watch for commands carrying arrays or variable-sized trailing data.
