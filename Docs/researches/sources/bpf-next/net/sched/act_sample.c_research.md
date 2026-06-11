# Research: sources/bpf-next/net/sched/act_sample.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_sample.c`
- Purpose: probabilistic packet sampling action integrating TC with the `psample` subsystem; packets are sampled with probability `1 / rate`.
- Important symbols/deps: `tcf_sample_init()` requires `TCA_SAMPLE_RATE` and `TCA_SAMPLE_PSAMPLE_GROUP`, resolves a `psample_group`, and optionally stores truncation state. `tcf_sample_act()` builds `psample_metadata`, copies `user_cookie` if present, fixes up ingress MAC visibility for a restricted set of device types, and calls `psample_sample_packet()`.
- Risks/study notes: replace handling only sets `truncate`/`trunc_size` when the attr is present, so absence on replace may leave previous truncation behavior intact. Device-type gating in `tcf_sample_dev_ok_push()` matters because ingress temporarily pushes the MAC header only for devices where that is meaningful. Offload support passes the resolved `psample_group` by reference-counted getter.
