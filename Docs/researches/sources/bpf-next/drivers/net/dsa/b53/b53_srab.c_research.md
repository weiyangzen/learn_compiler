# Research: sources/bpf-next/drivers/net/dsa/b53/b53_srab.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_srab.c`
- Purpose: SRAB-backed B53 transport driver for iProc/Northstar class SoCs, including optional per-port IRQ handling and SerDes lane integration.
- Important symbols: SRAB bridge registers (`B53_SRAB_*`), grant/operation helpers (`b53_srab_request_grant`, `b53_srab_op`), `b53_srab_ops`, per-port interrupt bookkeeping in `struct b53_srab_port_priv`, mux parsing in `b53_srab_mux_init()`, and optional SerDes lane mapping for ports 4/5.
- Dependencies/integration: platform-device based, uses MMIO bridge registers rather than direct switch mapping, integrates optional port IRQs into `b53_port_event()`, and wires SerDes support into phylink via `phylink_mac_select_pcs`, `serdes_map_lane`, and `serdes_link_set`.
- Risks/study notes: SRAB access is serialized by an explicit request/grant handshake before each op, so grant timing failures are a core risk. IRQ handling is optional per port and mainly meaningful for SGMII ports. Port mux configuration is essential for understanding whether ports 4/5 behave as SerDes, RGMII, GMII, or something else.
