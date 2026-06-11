# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.h`
Purpose: minimal local header for A80 USB CCU clock count. Important symbols/config: `CLK_NUMBER` is derived from the last DT binding clock (`CLK_USB_HSIC + 1`). Dependencies/integration: keeps the `clk_hw_onecell_data` size coupled to the binding namespace. Risks/study notes: this file is intentionally thin; the real surface area is in the binding headers and `.c` registration table.
