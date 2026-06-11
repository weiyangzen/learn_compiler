# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_csi2.h`
- Purpose: declarations and data structure for CSI-2 receiver subdevices.
- Important symbols/configuration: `CSI2_PAD_{SINK,SOURCE}`, `struct atomisp_mipi_csi2_device` containing subdev/media pads/current pad formats, and bridge/setup function prototypes.
- Dependencies: V4L2 subdev/control headers and public atomisp platform header.
- Integration role: shared contract for CSI-2 entity creation, registration, bridge parsing, and hardware configuration.
- Risks: small header, but it exposes only a single format array per pad, so state is simple and assumes sink/source mirroring behavior from the implementation.
- Study notes: useful mainly as a map of public entry points and pad numbering.
