# Research: sources/bpf-next/kernel/power/em_netlink_autogen.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/em_netlink_autogen.c`
- Purpose: auto-generated generic-netlink family registration for the device energy model API.
- Important symbols: per-command `nla_policy` arrays, `dev_energymodel_nl_ops[]`, multicast group table, and `dev_energymodel_nl_family`.
- Configuration and generation: generated from `Documentation/netlink/specs/dev-energymodel.yaml` by `tools/net/ynl/ynl-regen.sh`; family is `netnsok` and uses `parallel_ops`.
- Integration role: wires command numbers to the manual handlers in `em_netlink.c`, including `GET_PERF_DOMAINS` do/dump and `GET_PERF_TABLE` do.
- Risks and study notes: because it is generated, local manual edits are not durable; API changes should happen in the YAML spec and regeneration pipeline.
