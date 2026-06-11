# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k_common.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k_common.h`
Purpose: framing protocol contract for QCA serial Ethernet encapsulation. Important symbols are error codes (`QCAFRM_NOHEAD`, `QCAFRM_NOTAIL`, `QCAFRM_INVLEN`), MTU/frame bounds, `enum qcafrm_state`, `struct qcafrm_handle`, and the SPI/UART init helpers selecting different initial states. Study notes: `RMNET`-style aggregation is not involved here; this is a simple transport envelope with SPI-specific hardware-length preamble support.
