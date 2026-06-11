# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-jsl-phy.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-jsl-phy.c`
- Purpose: Jasper Lake/IPU6SE-style CSI2 PHY setup path using hub/PHY register programming rather than DWC test-interface flow.
- Important symbols: static `csi2_port_cfg` and `phy_port_cfg` tables describe lane-to-port wiring; `ipu6_isys_csi2_phy_config_by_port()` adjusts BB/AFE settings; `ipu6_isys_csi2_set_port_cfg()` chooses a SIP port configuration for 1/2/4 lanes; `ipu6_isys_jsl_phy_set_power()` applies timing, timer increment, port config, and RX control when powering on.
- Dependencies: ISYS platform CSI2 register definitions and the generic timing struct calculated by CSI2 code.
- Integration role: alternate `phy_set_power` backend for JSL-like hardware where enabling mostly means static register programming, not explicit power sequencing.
- Risks: power-off path is effectively a no-op; lane-count support is narrow and hard-coded; register tables capture board/silicon assumptions not validated at runtime beyond simple lane checks.
- Study notes: unlike DWC/MCD backends, this file is mostly configuration, not handshake-heavy control.
