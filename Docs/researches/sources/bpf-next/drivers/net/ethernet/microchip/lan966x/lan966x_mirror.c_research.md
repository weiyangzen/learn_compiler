# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mirror.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mirror.c`
- Purpose and symbols: ingress/egress mirroring offload. It validates the monitor port, enforces a single active monitor destination, programs mirror masks/registers, and reports mirror stats by diffing port stats into `flow_stats`.
- Integration, risks, study notes: plugs into tc matchall/flower action handling via `lan966x_port_tc` bookkeeping. The design only supports one monitor port for the device at a time; that global restriction is the main behavioral constraint.
