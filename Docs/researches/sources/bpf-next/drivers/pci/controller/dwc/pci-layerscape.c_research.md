# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape.c`
- Purpose: NXP Layerscape host-mode glue driver with PF LUT access, SCFG-assisted PME/L2 handling on some SoCs, and minimal DWC RC initialization quirks.
- Important symbols/configuration:
  - `struct ls_pcie_drvdata` supplies PF LUT offset, host ops, L2 exit callback, and SCFG/PM support flags.
  - `struct ls_pcie` tracks DWC pointer, PF LUT base, optional SCFG regmap/index, and endianness.
  - Core platform tweaks: clear multifunction bit, drop most message TLPs, and force outbound non-posted error forwarding.
- Dependencies:
  - DWC host init/suspend/resume helpers.
  - Optional SCFG syscon phandle `fsl,pcie-scfg` with index arguments for LS1021A/LS1043A paths.
- Integration role:
  - Host init is lightweight: fix error response, sanitize header type, and filter MSG TLPs before generic RC init.
  - PM noirq hooks delegate to generic DWC suspend/resume, but some SoCs need custom “exit from L2” sequences using SCFG or PF LUT debug registers before resume.
- Risks:
  - Probe rejects devices unless current header type looks like a bridge; if firmware/hardware state is unexpected, the driver bails out early.
  - PM behavior is SoC-specific; missing or incorrect SCFG setup breaks PME/L2 recovery paths.
- Study notes: this file is comparatively thin; most complexity is in platform-specific turnoff/L2-exit methods rather than initial link bring-up.
