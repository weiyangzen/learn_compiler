# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz9477_tc_flower.c

Source group: `group-002367-efcf75f75c42`
Grouped report: `Docs/researches/groups/group-002367-efcf75f75c42_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_tc_flower.c`
Purpose: TC flower offload frontend for KSZ9477 ACL hardware. It parses a narrow subset of flower matches/actions, translates them into ACL cache entries, sorts them by priority, and programs hardware through the ACL subsystem.

Important symbols/configuration:
- Supported keys are limited in `ksz9477_flower_parse_key()` to `FLOW_DISSECTOR_KEY_BASIC`, `FLOW_DISSECTOR_KEY_ETH_ADDRS`, and control metadata checks.
- L2 parsing in `ksz9477_flower_parse_key_l2()` supports exact EtherType and exact source/destination MAC matches only; masks must be full masks.
- `KSZ9477_MAX_TC` caps action priority to 7.
- Actions supported by `ksz9477_flower_parse_action()` are effectively only `FLOW_ACTION_PRIORITY`; `hw_tc` via `classid` is rejected.
- Add path: `ksz9477_cls_flower_add()` chooses the initial action-entry index, parses keys, attaches action, sorts ACL entries, then calls `ksz9477_acl_write_list()`.
- Delete path: `ksz9477_cls_flower_del()` removes all entries matching a cookie and rewrites the list.

Dependencies:
- Built directly on the ACL subsystem from `ksz9477_acl.c`.
- Depends on Linux flow dissector / tc flower APIs, plus DSA switch plumbing and extack reporting.

Integration role:
- This is the user-facing programmable classification layer for the family driver, but only for ingress ACL-style QoS priority rewrites based on L2 headers.
- It does not touch hardware directly; it edits the per-port ACL cache defined in the ACL module.

Risks:
- Feature coverage is intentionally narrow; unsupported keys/actions fail with extack, not fallback translation.
- Complex match expansion for simultaneous source and destination MAC consumes two ACL entries, so table exhaustion can happen quickly.
- There is no visible rollback if key parsing succeeds and action parsing later fails; partially staged cache state depends on caller behavior and entry accounting.
- `ingress` is accepted by the API but not used in the visible logic.

Study notes:
- The file is best read as a policy/validation layer above `ksz9477_acl.c`.
- Exact-match L2 classification plus priority rewrite is the only implemented offload path visible here; no VLAN/IP/L4 flower offload is present in this subset.
