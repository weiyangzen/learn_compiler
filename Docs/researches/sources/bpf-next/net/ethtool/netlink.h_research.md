# Research: sources/bpf-next/net/ethtool/netlink.h

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/netlink.h`
- Purpose: shared declarations and inline helpers for the ethtool generic-netlink subsystem.
- Important symbols: header parse/fill APIs, notify APIs, `ethnl_req_info`, `ethnl_reply_data`, `ethnl_request_ops`, socket-private types, update helpers (`ethnl_update_u32/u8/bool/binary/bitfield32`), reply-header sizing, and the large set of `extern` request-op/policy declarations.
- Dependencies: `linux/ethtool_netlink.h`, `netdevice.h`, `genetlink.h`, and `sock.h`.
- Integration role: public internal interface for all `net/ethtool/*.c` netlink handlers. It standardizes request/reply structure layout and mutation helpers.
- Risks: the inline update helpers quietly drive most SET semantics; misuse can produce partial updates or stale `mod` tracking. `ethnl_reply_header_size()` is intentionally an upper bound and must stay aligned with `ethnl_fill_reply_header()`.
- Study notes: `struct ethnl_request_ops` is the key abstraction. Almost every handler file is just an instance of this interface plus a policy array.
