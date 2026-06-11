# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-mcd-phy.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-mcd-phy.c`
- Purpose: MCD PHY backend for TGL/ADL-class ISYS hardware, including power/reference counting per PHY, common init, per-port configuration table writes, and port-to-PHY lane mapping.
- Important symbols: large `phy_reg` tables encode common and per-port x1/x2/x4 programming; `ipu6_isys_driver_port_to_phy_port()` translates driver port numbering to PHY-local channels; `ipu6_isys_mcd_phy_set_power()` reference-counts two shared PHY instances and sequences powerup, reset, common init, per-port config, ready poll, and powerdown.
- Dependencies: ISYS notifier state to inspect connected sensors and lane counts, hub PHY control/status registers, and port config data carried in `sensor_async_sd`.
- Integration role: shared-physical-PHY controller for multiple CSI ports; unlike the other backends it must account for multiple ports sharing one PHY block.
- Risks: configuration is table-driven and opaque; global static `phy_power_ref_count[]` is shared across devices and assumes only two PHYs; common init/config walks the notifier `done_list`, so correctness depends on async sensor discovery state.
- Study notes: this file is the clearest place to study physical lane topology for TGL/ADL-style IPU6 ISYS hardware.
