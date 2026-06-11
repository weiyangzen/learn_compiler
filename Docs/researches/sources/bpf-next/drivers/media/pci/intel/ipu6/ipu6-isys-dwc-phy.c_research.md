# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-dwc-phy.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-dwc-phy.c`
- Purpose: DWC D-PHY backend for certain IPU6 ISYS platforms, including direct register access, test-interface read/write, link-frequency to HSFREQ lookup, aggregated 4-lane mode, and power-up/down.
- Important symbols: low-level `dwc_dphy_*` register/test-IFC helpers; `freqranges[]` maps Mbps ranges to HSFREQ and oscillator targets; `ipu6_isys_dwc_phy_config()` programs PHY tuning, cfg clock range, and optional termination-calibration override; `ipu6_isys_dwc_phy_set_power()` handles single-PHY and aggregated dual-PHY bring-up.
- Dependencies: ISYS platform/base registers, buttress `ref_clk`, CSI2 link-frequency query via the `isys->csi2[port]` object.
- Integration role: platform-specific implementation behind `isys->phy_set_power`, called from CSI2 stream enable/disable.
- Risks: many magic register addresses/bitfields with no abstraction; aggregated 4-lane mode assumes even-numbered ports and paired PHY topology; timeout/error handling is register-centric and may be hard to debug on new silicon.
- Study notes: the `mbps = link_freq / 500000` conversion is key to understanding HSFREQ selection; this file is hardware bring-up logic more than media logic.
