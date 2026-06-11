# Research: sources/bpf-next/net/ipv4/fib_rules.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/fib_rules.c`
Purpose: IPv4 policy-routing rules implementation. It defines the IPv4-specific rule match fields, default rules, rule netlink encoding/decoding, lookup callbacks, and cache-flush behavior.

Important symbols/configuration: `struct fib4_rule` extends generic `fib_rule` with src/dst prefix fields, DSCP/TOS matching state, and optional `tclassid`; `fib4_rule_action()`, `fib4_rule_match()`, and `fib4_rule_suppress()` are the key lookup callbacks; `fib4_rule_configure()` parses rule attrs, validates DSCP/TOS semantics, unmerges local/main tables, allocates implicit tables, and updates netns flags; `fib4_rule_delete()` mirrors accounting cleanup; `fib4_rule_fill()` and `fib4_rule_nlmsg_payload()` serialize rules. `CONFIG_IP_ROUTE_CLASSID` adds classid accounting.

Dependencies: generic `fib_rules` core, DSCP helpers, FIB table lookup, l3mdev, per-net flags in `net->ipv4`, and `fib_unmerge()` from `fib_frontend.c`.

Integration role: this is the policy layer that `__fib_lookup()` uses before any table lookup. It decides which table to query, whether results are suppressed, and whether flow dissection is required for port/proto matching.

Risks: DSCP vs legacy TOS handling is nuanced; the code explicitly forbids ambiguous combinations and preserves old masked-TOS behavior. Rule install/delete mutates `fib_has_custom_rules` and `fib_rules_require_fldissect`, which affects fast paths elsewhere. Unmerging tables on rule changes is a structural side effect, not just metadata.

Study notes: start with `fib4_rules_ops_template`, then read `fib4_rule_configure()` and `fib4_rule_match()`. `__fib_lookup()` is the bridge from packet/flow lookup into the rules engine.
