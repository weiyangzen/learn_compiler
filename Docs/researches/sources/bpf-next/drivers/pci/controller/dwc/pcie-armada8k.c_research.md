# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-armada8k.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-armada8k.c`
- Purpose: Marvell Armada 8K host-only glue driver configuring multi-lane PHYs, controller mode, AXI cache/domain attributes, and basic INTx latch clearing.
- Important symbols/configuration:
  - `struct armada8k_pcie` tracks DWC pointer, two clocks, up to four PHY lanes, and lane count.
  - Vendor registers at `0x8000` control LTSSM, device type, link status, interrupt masks, and AXI cache/domain fields.
  - Host init sets RC mode, AxCache defaults, outer-shareable AxDomain, and enables INT A-D assertions.
- Dependencies:
  - DWC host init, generic PHY per lane, optional `"reg"` clock plus unnamed main clock.
- Integration role:
  - Probe enables clocks, maps DBI control space, initializes available PHYs, and then performs generic RC bring-up with platform host ops.
  - Interrupt handler merely clears latched controller interrupt causes; downstream device drivers handle the actual device IRQs.
- Risks:
  - `armada8k_pcie_disable_phys()` blindly iterates all four entries and calls PHY APIs even if some `phy[i]` are `NULL`; this relies on old bindings typically populating all lanes or on API tolerance not shown here.
  - PHY enable path does not unwind already-initialized earlier lanes on mid-loop failure.
- Study notes: this glue is mostly controller-side register programming; the link is considered up only when both PHY and RDLH bits are asserted.
