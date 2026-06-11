# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2_bridge.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2_bridge.c`
- Purpose: builds a software firmware-node graph for ACPI-described sensors and wires them into V4L2 async discovery, replacing older ad hoc gmin plumbing for newer paths.
- Important symbols/configuration: `gmin_cfg_get_*()` parses sensor properties from DMI quirks or ACPI `_DSM`; `atomisp_csi2_get_pmc_clk_nr_from_acpi_pr0()` and `atomisp_csi2_set_pmc_clk_freq()` derive and normalize PMC clocks; `atomisp_csi2_parse_sensor_fwnode()` fills `struct ipu_sensor`; async notifier callbacks bind discovered sensor subdevs to `isp->sensor_subdevs[port]`.
- Dependencies: ACPI, DMI, common clock framework, INT3472 GPIO mapping helpers, `ipu-bridge`, V4L2 fwnode/async APIs, and atomisp internal input-port accounting.
- Integration role: this is the discovery layer used by `atomisp_mipi_csi2_init()` / `atomisp_csi2_bridge_parse_firmware()` so the PCI ISP can expose media graph links to sensor subdevices on x86 tablets/laptops.
- Risks: success intentionally leaks bridge/mapping state to keep synthetic fwnodes alive across module removal; board quirks are hardcoded; incorrect ACPI/DMI data can misroute ports/lanes or clocks; VCM support is selectively disabled for specific sensors.
- Study notes: compare with `atomisp_gmin_platform.c`: this file is the modern async/fwnode path, while gmin is legacy platform-data style support.
