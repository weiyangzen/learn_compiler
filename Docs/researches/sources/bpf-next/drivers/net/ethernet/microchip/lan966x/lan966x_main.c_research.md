# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.c`
- Purpose and symbols: top-level platform driver and core datapath glue. It maps register targets, resets/initializes the switch, creates per-port netdevs/phylinks, handles CPU-port manual TX/RX, IFH encoding/decoding, hooks IRQs (xtr/ana/ptp/fdma), wires PTP/FDMA/VCAP/DCB/FDB/MDB subsystems, and owns probe/remove sequencing.
- Integration, risks, study notes: this is the integration spine for the whole LAN966x driver. Visible issues worth studying: `ndo_set_mac_address` does not call `eth_prepare_mac_addr_change`, PTP timestamp request/release is split across several TX paths, and cleanup/probe ordering is intricate because ports, IRQs, workqueues, FDMA, PTP, and VCAP all interact.
