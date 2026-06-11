# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_device.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_device.c`
- Purpose: defines global “device” methods: get/query context, query port/speed/GID data, enumerate open handles, and bridge legacy write commands through ioctl marshalling.
- Important symbols: `UVERBS_METHOD_INVOKE_WRITE` wraps any write/write_ex handler behind ioctl attrs; `UVERBS_METHOD_INFO_HANDLES` lists object IDs in a file’s `uobjects` list; `copy_port_attr_to_resp()` populates legacy-compatible query-port response fields; `GET_CONTEXT` allocates and initializes an `ib_ucontext`; `QUERY_GID_TABLE` and `QUERY_GID_ENTRY` handle variable-size table/entry copies.
- Dependencies/config: uses `uapi_get_method()`, `ib_query_port()`, `rdma_query_gid_table()`, `rdma_get_gid_attr()`, `rdma_is_grh_required()`, `rdma_cap_opa_ah()`, and ucontext allocation helpers.
- Integration role: the global object root for context establishment and device introspection; also the compatibility bridge that lets ioctl drive old write handlers.
- Risks: handle enumeration is snapshot-style under a spinlock and truncates to output buffer size; variable `entry_size` GID table copying must preserve zero-fill semantics; `GET_CONTEXT` partially publishes support bits before actual context init, so callers must still handle later failures.
- Study notes: this file is the best place to see how the new ioctl framework coexists with legacy write ABI without duplicating driver handlers.
