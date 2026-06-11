# Research: sources/bpf-next/include/linux/sunxi-rsb.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunxi-rsb.h`
Purpose: device-model interface for Allwinner Reduced Serial Bus slave devices and drivers. Important symbols/config: `struct sunxi_rsb_device`, `struct sunxi_rsb_driver`, drvdata accessors, driver registration helpers, `module_sunxi_rsb_driver`, and managed regmap initialization via `devm_regmap_init_sunxi_rsb()`. Dependencies/integration: integrates custom bus devices with the generic driver model and regmap. Risks/study notes: runtime address (`rtaddr`) and hardware address (`hwaddr`) are distinct and meaningful; bus drivers must use the custom registration path rather than plain platform-driver patterns.
