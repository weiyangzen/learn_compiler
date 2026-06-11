# Research: sources/bpf-next/drivers/video/fbdev/via/via_utility.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_utility.c`
Purpose: misc state-query and gamma-LUT utilities exposed through ioctls. Important symbols: `viafb_get_device_support_state()`, `viafb_get_device_connect_state()`, `viafb_lcd_get_support_expand_state()`, `viafb_set_gamma_table()`, `viafb_get_gamma_table()`, `viafb_get_gamma_support_state()`. Dependencies/integration: called from the ioctl switch in `viafbdev.c`; depends on global chip/device status and direct DAC/LUT port I/O. Risks/study notes: support/connect-state logic is narrow, e.g. LCD support only checks `VT1631_LVDS`, and mobile-state detection ignores the return value of `viafb_lcd_get_mobile_state()`; gamma programming behavior changes when multiple active devices are present.
