# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.c

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.c`
- Purpose: shared/core ASP 2.0 platform driver. It owns probe/remove/PM, top-level interrupt handling, shared filter tables, wake IRQ setup, shared clock control, and platform-version capability selection.
- Important symbols/configuration: `bcmasp_probe()` maps MMIO, enables the clock, requests the main IRQ, populates MDIO children, allocates shared MDA/network filter tables, creates per-port interfaces, and registers netdevs. `bcmasp_isr()` demultiplexes shared interrupt status into RX/TX/PHY handling per interface. `bcmasp_set_pdata()` and `bcmasp_of_match` select SoC-version behavior (`v21`, `v22`, `v30`) such as filter counts, channel offsets, clock-select function, and optional EEE fixup.
- Dependencies: depends on `bcmasp.h`/`bcmasp_intf_defs.h` for register layout and shared structs; on `bcmasp_intf.c` for interface creation/suspend/resume; on platform/OF/clock APIs; on phylib for `phy_mac_interrupt()`.
- Integration role: this is the shared-resource manager above all ports. It abstracts common hardware blocks such as interrupt controller, clocking, RX filters, and wakeup IRQs, while delegating port-specific MAC/DMA details to `bcmasp_intf.c`.
- Risks: filter programming is nontrivial and split across shared arrays with port ownership and paired wake-filter slots; mistakes here can cross-impact multiple interfaces. Shared clock gating is reference-like but not refcounted with an explicit object, so correctness relies on careful bitmask logic. The WoL path mixes MAC wake, PHY wake, and shared IRQ state.
- Study notes: two distinct filter systems exist: MDA filters for address-based receive selection and “network filters” for ethtool wake patterns. Platform data materially changes hardware topology: `v30` reduces filter counts and moves `tx_chan_offset`/`rx_ctrl_offset`.
