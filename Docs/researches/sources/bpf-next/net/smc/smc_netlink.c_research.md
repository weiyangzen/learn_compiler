# Research: sources/bpf-next/net/smc/smc_netlink.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_netlink.c`
Purpose: registers the SMC generic-netlink family and binds command IDs to dump/doit handlers.

Important symbols/config:
- `smc_gen_nl_ops[]` maps commands for system info, link groups, devices, stats, UEID/SEID, and handshake-limitation controls.
- `smc_gen_nl_family` sets `SMC_GENL_FAMILY_NAME`, version, policy, `netnsok = true`, and reserved op range.
- `smc_gen_ueid_policy` validates UEID string payload length.

Dependencies/integration:
- Thin dispatcher over handlers implemented in `smc_core.c`, `smc_ib.c`, `smc_ism.c`, `smc_stats.*`, and CLC-related code.
- This is the main administrative/inspection userspace API for the subsystem in this subset.

Risks:
- Command surface includes admin-only mutators and unprivileged dumpers; policy correctness matters.
- `smc_gen_nl_policy` rejects unexpected attrs globally except where per-op policy overrides are supplied.

Study notes:
- Useful as an index of exposed management capabilities.
