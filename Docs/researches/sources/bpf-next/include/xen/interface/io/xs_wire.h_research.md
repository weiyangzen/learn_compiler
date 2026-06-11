# Research: sources/bpf-next/include/xen/interface/io/xs_wire.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/io/xs_wire.h`
- Purpose: XenStore daemon/client wire protocol definition for socket/ring messaging.
- Important symbols: `enum xsd_sockmsg_type`, `struct xsd_sockmsg`, `struct xenstore_domain_interface`, ring constants such as `XENSTORE_RING_SIZE`, payload/path limits, and server feature bits like `XENSTORE_SERVER_FEATURE_RECONNECTION`.
- Dependencies/integration: used by XenStore user/kernel clients and shared-memory transport; `xenbus.h` in the Linux tree references `struct xenstore_domain_interface`.
- Risks: payload and path maxima are protocol constraints; violating `XENSTORE_PAYLOAD_MAX` is explicitly called a protocol error. `xsd_errors[]` depends on errno names being in scope where included.
- Study notes: distinguish synchronous replies from async watch events; both travel through the same response ring.
