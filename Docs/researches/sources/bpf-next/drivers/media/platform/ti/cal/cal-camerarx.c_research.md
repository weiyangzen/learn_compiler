# Research: sources/bpf-next/drivers/media/platform/ti/cal/cal-camerarx.c

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/cal-camerarx.c`
Implements the TI CAL CAMERARX CSI-2 receiver/PHY-side V4L2 subdevice: DT endpoint parsing, per-instance register/regmap setup, lane/polarity programming, D-PHY timing calculation from upstream link frequency, power/reset sequencing, IRQ enablement, routing/state management, and stream propagation to the remote sensor/bridge. Key symbols are `cal_camerarx`, `cal_camerarx_start()/stop()`, `cal_camerarx_get_ext_link_freq()`, the pad ops, and the create/destroy helpers that register each CAMERARX instance as a media entity. Dependencies are CAL core data (`cal.h`, `cal_regs.h`), syscon/regmap fields, V4L2 routing/state APIs, and an upstream source subdevice discovered from OF graph. Main visible risk: `cal_camerarx_get_ext_link_freq()` calls `v4l2_subdev_get_locked_active_state()` and has early returns without any matching unlock, which looks like a lock leak; more broadly, the stream enable path assumes simple 1:1 routing/stream usage even though multistream state is partially supported.
