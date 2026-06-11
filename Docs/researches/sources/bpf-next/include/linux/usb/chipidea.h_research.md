# Research: sources/bpf-next/include/linux/usb/chipidea.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/chipidea.h`
Purpose: platform-data and role-management contract for ChipIdea dual-role USB controllers. Important symbols are `struct ci_hdrc_cable`, `struct ci_hdrc_platform_data`, a large flag set (`CI_HDRC_*`), event IDs for `notify_event`, extcon/pinctrl/regulator hooks, and management helpers `ci_hdrc_add_device`, `ci_hdrc_remove_device`, `ci_hdrc_query_available_role`. Dependencies include extcon, OTG, PHY, regulator, pinctrl, and platform-device APIs; this is the glue layer between SoC board description and the core ChipIdea controller driver. Risk: flags encode many hardware quirks and ownership assumptions, so bad platform data can produce subtle role-switching, DMA, or power bugs.
