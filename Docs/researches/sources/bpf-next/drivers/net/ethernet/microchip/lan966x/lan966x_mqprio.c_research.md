# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mqprio.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mqprio.c`
- Purpose and symbols: minimal mqprio offload glue; only accepts `NUM_PRIO_QUEUES` traffic classes and maps each class to one queue via `netdev_set_num_tc`/`netdev_set_tc_queue`.
- Integration, risks, study notes: intentionally simple and acts mostly as netdev queue metadata setup for higher-level schedulers like ETS/TAPRIO/CBS. Anything other than 8 classes is rejected outright.
