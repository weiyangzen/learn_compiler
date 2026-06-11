# Research: sources/bpf-next/net/ipv6/fib6_rules.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/fib6_rules.c`
- Purpose: IPv6 policy-routing rule implementation on top of generic `fib_rules`.
- Important symbols: `struct fib6_rule` extends `fib_rule` with IPv6 src/dst prefixes, flowlabel, DSCP, and masks; `fib6_lookup()` / `fib6_rule_lookup()` choose between fast-path default tables and full rule evaluation; rule callbacks include `fib6_rule_match()`, `fib6_rule_action()`, `fib6_rule_suppress()`, `fib6_rule_configure()`, and `fib6_rule_fill()`.
- Dependencies: generic fib_rules core, IPv6 FIB tables/routes, DSCP helpers, l3mdev flow adjustment, netlink rule attributes, per-net registration via `pernet_operations`.
- Integration role: backs `ip -6 rule` policy routing and provides the rule-aware lookup path used when custom IPv6 rules exist.
- Risks: dual semantics for legacy TOS vs explicit DSCP are subtle (`dscp_full` guards ambiguity); source-address-dependent rules may defer matching until a route candidate provides a suitable source; fast-path bypasses generic rules when only default local/main rules exist.
- Study notes: follow `fib6_rule_configure()` and `fib6_rule_match()` together to see how user netlink attributes become runtime matching state, then inspect `fib6_lookup()` for the optimization split.
