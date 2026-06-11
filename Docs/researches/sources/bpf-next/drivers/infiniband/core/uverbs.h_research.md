# Research: sources/bpf-next/drivers/infiniband/core/uverbs.h

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs.h`
Purpose: internal header for the `ib_uverbs` subsystem, defining core device/file/event object types and shared helpers used by userspace verbs command handlers.

Important symbols/configuration:
- Inline helpers: `ib_uverbs_init_udata()`, `ib_uverbs_init_udata_buf_or_null()`, `make_port_cap_flags()`, `ib_uverbs_get_async_event()`, `ib_uverbs_dmabuf_done()`.
- Core object types: `ib_uverbs_device`, `ib_uverbs_event_queue`, `ib_uverbs_async_event_file`, `ib_uverbs_completion_event_file`, `ib_uverbs_dmabuf_file`.
- Event-bearing wrappers: `ib_uevent_object`, `ib_usrq_object`, `ib_uqp_object`, `ib_uwq_object`, `ib_ucq_object`, `ib_uxrcd_object`.
- Flow-spec overlay union `ib_uverbs_flow_spec` bridges UAPI spec variants to kernel parsing.
- Declares many cross-file entry points used by command code and event code.

Dependencies:
- RDMA core headers for verbs, umem, UAPI structs, standard object IDs, and named ioctl infrastructure.
- Linux object/lifetime primitives: `kref`, `completion`, `srcu`, `rb_root`, `cdev`.

Integration role:
- Central type contract between command parsing (`uverbs_cmd.c`), event machinery, mmap/dmabuf support, and the rest of `ib_uverbs`.
- Encodes lifetime rules directly in comments; those rules are as important as the struct layouts.

Risks:
- Many structs embed `ib_uobject`; reference ownership between VFS, main uverbs file, async/completion event files, and destroy paths is subtle.
- `make_port_cap_flags()` intentionally preserves a historical ABI quirk around `IB_UVERBS_PCF_IP_BASED_GIDS`; changes must remain ABI-compatible.

Study notes:
- The lifetime comment block at the top is worth treating as design documentation.
- `ib_uverbs_get_async_event()` shows the default-vs-explicit async-event-file pattern used by object creation code.
