# Research: sources/bpf-next/include/trace/events/fib6.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fib6.h`
- Purpose: IPv6 counterpart to `fib.h`, tracing `fib6_table_lookup` results.
- Important symbols/config: captures table id, derived error from route type, flowlabel/TCLASS, scope, flags, IPv6 src/dst, TCP/UDP ports, protocol, route type context via `fib6_result`, device name, and IPv6 gateway.
- Dependencies/integration: depends on IPv6 flow/routing structures (`flowi6`, `fib6_result`, `fib6_table`) and helpers like `flowi6_get_flowlabel`, `ip6_tclass`, `ip6_rt_type_to_error`.
- Risks/study notes: gateway handling distinguishes null entry vs populated nexthop; no explicit fallback initialization if `res->f6i != null_entry` and `res->nh == NULL`, so call-site expectations matter. Study the relation between `res->fib6_type`, printed `err`, and actual route semantics.
