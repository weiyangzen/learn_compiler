# Research: sources/bpf-next/net/netlink/policy.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/policy.c`
Implements netlink policy advertisement: collection/deduplication of `nla_policy` tables, nested-policy discovery, serialized dump iteration, per-attribute size estimation, and encoding of policy metadata into netlink attributes. This is what backs `CTRL_CMD_GETPOLICY` and extack policy detail.

Key symbols: `struct netlink_policy_dump_state`, `netlink_policy_dump_add_policy()`, `netlink_policy_dump_get_policy_idx()`, `netlink_policy_dump_loop()`, `netlink_policy_dump_attr_size_estimate()`, `netlink_policy_dump_write_attr()`, and `netlink_policy_dump_write()`. Supported attribute typing and validation encodings cover nested policies, numeric ranges/masks, lengths, bitfields, and signed/unsigned types.

Dependencies/integration: consumes `struct nla_policy` and netlink attribute helpers from `<net/netlink.h>`, and is used directly by `genetlink.c` and indirectly by `af_netlink.c` extack TLV generation. Dump state is long-lived across multipart dumps.

Risks/study notes: nested-policy expansion is incremental and may reallocate state; error handling tries to preserve unwind semantics, so partial state after failure is intentional. Size estimation is approximate and guarded by `WARN_ON`, so callers must still handle `-ENOBUFS`.
