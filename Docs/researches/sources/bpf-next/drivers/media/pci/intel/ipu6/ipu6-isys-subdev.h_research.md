# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.h`
- Purpose: declares the reusable ISYS subdevice wrapper and the generic subdev helper APIs.
- Key symbols/config: `struct ipu6_isys_subdev` embeds `v4l2_subdev`, supported code table, pads, optional control initializer, and a `source` field representing the SSI stream source; `to_ipu6_isys_subdev()` is the core cast helper.
- Dependencies/integration/risks: consumed by CSI-2 receiver code and video stream setup; `supported_codes` is caller-owned policy, so wrong tables will propagate into format negotiation and MIPI DT selection; routing and format helpers assume modern streams-capable subdev state.
