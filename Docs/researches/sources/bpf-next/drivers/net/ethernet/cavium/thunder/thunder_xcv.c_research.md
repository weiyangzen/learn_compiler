# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_xcv.c

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_xcv.c`
Minimal PCI driver for the Thunder XCV block used with RGX/RGMII. It exposes two global helper routines to initialize the block and change link speed/state.

Important symbols/configuration: singleton `xcv`, register definitions for `XCV_RESET`, `XCV_DLL_CTL`, `XCV_CTL`, `XCV_BATCH_CRD_RET`; exported `xcv_init_hw()` and `xcv_setup_link()`; simple probe/remove around BAR mapping.

Dependencies/integration: consumed by `thunder_bgx.c` when handling RGX-based RGMII ports. It does not create a netdev; it exists as a support block driver.

Risks: global singleton design means only one active XCV context is expected; there is no locking around exported helpers; `xcv_setup_link()` hardcodes speed encoding and direct reset sequencing, so caller ordering matters.

Study notes: read this as a hardware-side helper, not as a full network driver. The important integration point is `bgx_lmac_rx_tx_enable()`/`bgx_sgmii_change_link_state()` calling into it.
