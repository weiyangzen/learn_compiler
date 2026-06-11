# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ets.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ets.c`
- Purpose and symbols: ETS/DWRR offload for port scheduler elements. `lan966x_ets_hw_cost` derives hardware cost from relative weights, and add/delete program `QSYS_SE_DWRR_CFG` and `QSYS_SE_CFG`.
- Integration, risks, study notes: expects exactly `NUM_PRIO_QUEUES` bands and a very specific `priomap` ordering (`7 - i`), so it is not a generic ETS implementation. Study the priority ordering rule first; it explains most validation failures.
