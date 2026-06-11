# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.c`
- Purpose: V4L2 subdevice implementation for the AtomISP CSI-2 receiver blocks plus low-level CSI timing programming for ISP2401.
- Important symbols/configuration: `atomisp_csi2_set_ffmt()` propagates sink format to source and clamps dimensions; `mipi_csi2_init_entities()` builds the subdev/media entity; `atomisp_csi2_configure_isp2401()` calculates settle/termen values from `V4L2_CID_LINK_FREQ` and writes CSI receiver registers through `atomisp_css2_hw_store_32()`.
- Dependencies: V4L2 subdev/media APIs, global input format table `atomisp_in_fmt_conv` from `atomisp_subdev.c`, register definitions in `atomisp-regs.h`, and CSS MMIO helpers from the compatibility layer.
- Integration role: sits between sensor subdevices and the ISP subdevice in the media graph; format negotiation and per-port CSI programming happen here before/while streaming.
- Risks: only minimal format transformation is implemented; source always mirrors sink, DPCM decompression is explicitly unimplemented, and ISP2401 register timing depends on optional `LINK_FREQ` control availability.
- Study notes: read this together with `atomisp_csi2_bridge.c` and `atomisp_subdev.c`; together they explain how ACPI-discovered sensors are attached and how their bus formats reach the ISP.
