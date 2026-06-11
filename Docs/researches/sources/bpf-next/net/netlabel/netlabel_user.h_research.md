# Research: sources/bpf-next/net/netlabel/netlabel_user.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_user.h`
- Purpose: small shared header for Netlink/audit helpers.
- Important symbols: inline `netlbl_netlink_auditinfo()` populates `struct netlbl_audit` from current task state; declarations for `netlbl_netlink_init()` and `netlbl_audit_start_common()`.
- Dependencies: audit APIs, Generic Netlink headers, `net/netlabel.h`.
- Integration role: common include for NetLabel Netlink handlers that need caller audit metadata or bootstrap declarations.
- Risks: none beyond relying on current-task audit/LSM context at message handling time.
- Study notes: this header is intentionally thin; most user-interface ABI detail lives in the per-family headers.
