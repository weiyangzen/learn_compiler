# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_internal.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_internal.h`
- Purpose: central internal definitions for the PCI driver’s device-wide and input-topology state.
- Important symbols/configuration: hardware revision helpers like `IS_HWREVISION`; queue/event/timeout constants such as `ATOMISP_CSS_Q_DEPTH`; `struct atomisp_input_subdev` models each sensor path; `struct atomisp_device` aggregates V4L2/media devices, subdevice state, CSI ports, sensor arrays, saved registers, CSS environment, DFS, and synchronization primitives.
- Dependencies: public platform headers, V4L2 async/media APIs, CSS headers, CSI2/subdev/compat headers, and firmware/PM kernel infrastructure.
- Integration role: nearly every source file here depends on this header; it is the state backbone threading together discovery, media graph, CSS runtime, PM, and interrupt recovery.
- Risks: very large mutable aggregate encourages tight coupling; many subsystems share a single `mutex` plus extra spinlocks, so ordering bugs are plausible; constants like queue depth and timeout values materially shape runtime behavior.
- Study notes: `struct atomisp_device` and `struct atomisp_input_subdev` are the quickest way to orient yourself across files.
