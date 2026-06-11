# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.h`
- Purpose: constants, state structs, and prototypes for mqprio offload.
- Important symbols/config: descriptor defaults for ETHOFLD SW/HW TX/RX/FL queues, `CXGB4_FLOWC_WAIT_TIMEOUT`; `enum cxgb4_mqprio_state`; `struct cxgb4_tc_port_mqprio` stores active mqprio config, per-netdev `eosw_txq` array, and TC-to-hardware-class map; `struct cxgb4_tc_mqprio` carries adapter-wide refcount and mutex.
- Dependencies: `net/pkt_sched.h`, `struct sge_eosw_txq`.
- Integration role: shared state between mqprio setup paths and adapter shutdown/cleanup.
- Risks: array sizes are driven by `TC_QOPT_MAX_QUEUE` and `adap->tids.neotids`; mismatches with runtime hardware limits would be serious.
- Study notes: this header is the quickest way to see that mqprio uses both per-port and adapter-wide state.
