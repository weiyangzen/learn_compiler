# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_police.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_police.c`
- Purpose and symbols: ingress policer offload for a single per-port policer slot, converting byte/s and burst settings into ANA policer register units and exposing add/delete/stats helpers keyed by `police_id`.
- Integration, risks, study notes: tied to tc flower/matchall action parsing and per-port `lan966x_port_tc` bookkeeping. Limits are explicit: ingress only, no pps/peakrate/avrate/overhead, no shared-ingress-block support, and only one policer per port.
