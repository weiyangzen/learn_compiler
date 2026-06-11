# Research: sources/bpf-next/net/smc/smc_netlink.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_netlink.h`
Purpose: shared generic-netlink declarations and dump-context layout.

Important symbols/config:
- `extern struct genl_family smc_gen_nl_family`
- `struct smc_nl_dmp_ctx { int pos[3]; }`
- `smc_nl_dmp_ctx()` accessor for `netlink_callback->ctx`

Dependencies/integration:
- Dump iterators across core, IB, and ISM reuse the `pos[]` slots for pagination state.

Risks:
- `pos[3]` is loosely structured; each dumper assigns its own meaning, so cross-file consistency is convention-based.

Study notes:
- Small header, but explains the pagination state seen in all dump handlers.
