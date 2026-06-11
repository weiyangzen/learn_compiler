# Research: sources/bpf-next/net/core/fib_rules.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/fib_rules.c`
- Purpose: generic routing rules engine shared across families, including rule registration, lookup, netlink add/delete/dump, notifier emission, and device-name attachment/detachment.
- Core data path: `fib_rules_lookup()` walks `ops->rules_list` under RCU, applies common selectors (`iif`, `oif`, mark/mask, tunnel ID, l3mdev, UID, ports, proto), handles `FR_ACT_GOTO` chains, delegates family-specific match/action/suppress via `INDIRECT_CALL_MT`, and returns the matched rule with refcounting unless `FIB_LOOKUP_NOREF`.
- Registration/model: `fib_rules_register()` duplicates family ops per namespace after validating required callbacks and `rule_size`; `fib_default_rule_add()` seeds default table rules; unregister cleans rules and frees via RCU.
- Netlink control plane: `fib_newrule()` / `fib_delrule()` parse `FRA_*` attrs with `fib_rule_policy`, build a generic `fib_rule`, let family ops configure/delete specifics, maintain ordered insertion by `pref`, manage unresolved goto targets, emit FIB notifiers, and send rtnetlink notifications via `notify_rule_change()`.
- Device-name integration: rules can match `iifname`/`oifname`; RTNL-side helpers translate them to ifindexes when devices exist, and the netdevice notifier updates/detaches indexes on register/changename/unregister.
- Dependencies/config: integrates with per-net `rules_ops`, rtnetlink registration, FIB notifier infrastructure, `l3mdev`, UID namespaces, tunnel metadata, and family-specific IPv4/IPv6 rule ops. Port-mask and l3mdev support are validated explicitly.
- Risks/study notes: goto handling is subtle. Backward jumps are prohibited, unresolved targets are tracked, and deleting a target rule retargets goto users to the next rule with the same priority or leaves them unresolved. The common matcher uses `READ_ONCE` on interface indexes/flags, reflecting concurrent device attach-detach updates.
