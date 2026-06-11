# Research: sources/bpf-next/drivers/net/ethernet/google/gve/Makefile

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/Makefile`
Purpose: build composition for the Google Virtual NIC driver.

Important symbols/configuration:
- Main object: `obj-$(CONFIG_GVE) += gve.o`
- Core object list:
  - `gve_main.o gve_tx.o gve_tx_dqo.o gve_rx.o gve_rx_dqo.o gve_ethtool.o gve_adminq.o gve_utils.o gve_flow_rule.o gve_buffer_mgmt_dqo.o`
- Optional PTP object:
  - `gve-$(CONFIG_PTP_1588_CLOCK) += gve_ptp.o`

Dependencies:
- `CONFIG_GVE`, optional `CONFIG_PTP_1588_CLOCK`.

Integration role:
- Shows the driver is split by datapath format (`gqi` vs `dqo`) and has separate admin, ethtool, flow-rule, and PTP components.

Risks:
- Optional PTP object means some declarations in headers are conditional and may stub out.

Study notes:
- Useful for orienting code reading: `gve_adminq.c` is only one part of a larger multi-file driver.
