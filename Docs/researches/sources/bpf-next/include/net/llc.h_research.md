# Research: sources/bpf-next/include/net/llc.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc.h`
- Purpose: top-level public LLC SAP header defining addressing, SAP object layout, socket hash structures, lifecycle APIs, and optional proc/sysctl hooks.
- Important symbols: `struct llc_addr`, `struct llc_sap`, `llc_sk_dev_hash()`, `llc_sk_laddr_hash()`, and refcount helpers `llc_sap_hold/put`.
- Dependencies: generic net core types (`net_device`, `packet_type`, `sk_buff`), hash/jhash helpers, RCU lists, and LLC socket internals referenced indirectly.
- Integration role: `llc_sap` is the hub between frame reception, SAP state machine, and LLC sockets. The hash tables split lookup by bound device and by local address.
- Risks: laddr hashing uses only `laddr->mac`, not `lsap`, so callers must understand the surrounding lookup logic; concurrency is mixed (`spinlock_t`, RCU, refcounting), so lifetime mistakes are plausible around SAP lookup/removal.
- Study notes: this header is mostly interface and object-shape definition. To understand behavior, connect it with `llc_conn.h`, `llc_s_*`, and the receive/send entry points declared here.
