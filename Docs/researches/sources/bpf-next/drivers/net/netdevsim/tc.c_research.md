# Research: sources/bpf-next/drivers/net/netdevsim/tc.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/tc.c`
Minimal TC/qdisc integration layer for netdevsim. It forwards block setup to BPF TC handling, accepts TAPRIO and ETS replace/destroy commands, and synthesizes stats responses (`nsim_taprio_stats`, `_bstats_update`). Dependencies are packet scheduler/classifier APIs and `nsim_bpf_setup_tc_block_cb()`. Study notes: behavior is intentionally shallow; unsupported TC setup types return `-EOPNOTSUPP`, so this file is mainly a control-path compatibility shim.
