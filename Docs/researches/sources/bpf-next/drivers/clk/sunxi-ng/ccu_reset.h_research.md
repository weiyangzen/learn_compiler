# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_reset.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_reset.h`
Purpose: reset map/type header for the CCU framework. Important symbols/config: `struct ccu_reset_map`, `struct ccu_reset`, and `rcdev_to_ccu_reset()`. Dependencies/integration: every SoC CCU driver provides a static reset map consumed by the common probe path. Risks/study notes: map entries are purely register/bit pairs; there is no per-reset metadata, so sequencing policy must live in consumers or probe code.
