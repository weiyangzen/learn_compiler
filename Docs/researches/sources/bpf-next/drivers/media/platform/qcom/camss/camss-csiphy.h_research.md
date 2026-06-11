# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy.h

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy.h`
- Purpose: shared CSIPHY interface/header defining lane config, format descriptors, per-instance state, and the hardware-op contract used by generic and SoC-specific code.
- Important symbols: `struct csiphy_lanes_cfg`, `struct csiphy_config`, `struct csiphy_formats`, `struct csiphy_hw_ops`, `struct csiphy_device_regs`, and `struct csiphy_device`; pad indices are `MSM_CSIPHY_PAD_SINK`/`SRC`.
- Dependencies/integration: this header binds the common V4L2 subdevice layer to low-level PHY backends through `struct csiphy_hw_ops`; `struct csiphy_device` embeds clocks, supplies, pad formats, runtime config, MMIO bases, and backend-selected register metadata.
- Risks/study notes: `struct csiphy_device_regs` stores a pointer to `struct csiphy_lane_regs`, making the generic layer indirectly dependent on the table-driven backend format; format support is intentionally minimal here (`code` + `bpp`) compared with the richer `camss-format.h` helpers.
