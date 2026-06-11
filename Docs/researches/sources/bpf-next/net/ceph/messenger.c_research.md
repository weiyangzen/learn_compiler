# Research: sources/bpf-next/net/ceph/messenger.c

Source group: `group-004044-f94745c09129`
Grouped report: `Docs/researches/groups/group-004044-f94745c09129_research.md`

## `sources/bpf-next/net/ceph/messenger.c`
- Purpose: common messenger core for Ceph connections: lifecycle, socket callbacks, worker scheduling, message ownership/queues, address parsing, and page-backed data iteration used by both msgr1 and msgr2.
- Important symbols: connection flag helpers (`ceph_con_flag_*`), socket state transitions (`con_sock_state_*`), transport entry points (`ceph_tcp_connect()`, `ceph_con_close_socket()`), worker loop (`ceph_con_workfn()`), fault handling (`con_fault()`), connection API (`ceph_con_init/open/close/send/keepalive()`), message allocation/refcount (`ceph_msg_new2()`, `ceph_msg_get/put()`), and `ceph_msg_data_cursor_*()` for pagelist/pages/bio/bvec/iov_iter payload traversal.
- Configuration/dependencies: uses kernel sockets/TCP, workqueues, slab cache, net namespaces, CRC32C, page/bio/iov_iter helpers, and dispatches protocol-specific work to `ceph_con_v1_*` or `ceph_con_v2_*` based on `ceph_msgr2(...)`. `CONFIG_BLOCK` adds BIO-backed payload support.
- Integration role: this is the protocol-agnostic spine beneath monitor/OSD/MDS clients. It owns retry/backoff, write-pending and keepalive semantics, sent-vs-queued message tracking, incoming allocation via `ops->alloc_msg`, and generic refcount handoff through `ops->get/put`.
- Risks: correctness depends on subtle lock/flag/state interactions between socket callbacks, worker execution, and protocol handlers; refcount misuse would leak or UAF `ceph_msg`/`ceph_connection`; cursor logic spans many backing-store types and is easy to break when extending payload formats.
- Study notes: start with `ceph_con_workfn()` and `con_fault()`, then trace `ceph_con_send()` -> `ceph_con_get_out_msg()` -> protocol-specific write path. The cursor helpers are central for understanding how message data moves without flattening into a contiguous buffer.
