# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_goto.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_goto.c`
- Purpose and symbols: tiny wrapper around `vcap_enable_lookups` for tc flower “goto chain” behavior, with add/delete helpers translating VCAP-specific errors into extack messages.
- Integration, risks, study notes: fully dependent on VCAP client API; the value is mostly policy/error translation. It is a good entry point for understanding how tc chain semantics are mapped onto switch lookup stages.
