# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_subdev.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_subdev.c`
- Purpose: ISP V4L2 subdevice implementation, input-format conversion tables, crop/compose/format negotiation, control creation, and video-node/subdev initialization.
- Important symbols/configuration: `atomisp_in_fmt_conv[]` is the canonical sensor-mbus-to-AtomISP-input mapping; `atomisp_subdev_set_selection()` drives crop/compose behavior and updates CSS effective resolution and DVS envelopes; `atomisp_subdev_set_ffmt()` propagates sink format into CSS input settings and default ISYS config; `ctrl_run_mode`, `ctrl_vfpp`, and related custom controls seed driver policy knobs.
- Dependencies: V4L2 subdev/media/VB2 APIs, CSS configuration helpers from the compatibility layer, and internal video/subdevice infrastructure.
- Integration role: this file bridges media-controller pad operations to CSS stream configuration. Sensor mbus formats, crop rectangles, compose sizes, and run-mode controls all enter the system here before buffers ever stream.
- Risks: selection logic mixes V4L2 geometry handling with CSS-specific side effects; source-pad behavior changes by run mode and VFPP control; compressed-format support is partial; many hidden assumptions about raw vs converted formats affect crop/padding math.
- Study notes: start with `atomisp_in_fmt_conv[]`, then `atomisp_subdev_set_ffmt()`, then `atomisp_subdev_set_selection()`. Those three explain how sensor bus format and geometry become CSS input and output configuration.
