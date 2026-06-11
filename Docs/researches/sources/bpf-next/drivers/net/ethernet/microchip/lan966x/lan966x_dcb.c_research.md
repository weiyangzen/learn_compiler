# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_dcb.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_dcb.c`
- Purpose and symbols: DCBNL support for app priority and rewrite mappings, plus apptrust policy selection between DSCP/PCP combinations. Core helpers are `lan966x_dcb_app_update`, `lan966x_dcb_ieee_{setapp,delapp}`, `lan966x_dcb_{setrewr,delrewr}`, and `lan966x_dcb_init`.
- Integration, risks, study notes: ties Linux DCB state into `lan966x_port_qos_set` and treats DSCP mappings as global by replicating them across ports. Visible limitation: only a small fixed apptrust policy set is supported, and policy matching is order-sensitive by design.
