# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_cbs.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_cbs.c`
- Purpose and symbols: implements CBS offload add/delete via scheduler element registers; computes `cir` and `cbs` from `tc_cbs_qopt_offload`, maps queue to `SE_IDX_QUEUE + port * NUM_PRIO_QUEUES + queue`, and toggles AVB/frame mode in `QSYS_SE_CFG`.
- Integration, risks, study notes: depends on TC offload API and hardware register macros. Validation is strict and only accepts sane slopes/credits. Watch the unit conversions: idle slope becomes 100 kbps units and burst becomes 4 KB units, so precision is intentionally coarse.
