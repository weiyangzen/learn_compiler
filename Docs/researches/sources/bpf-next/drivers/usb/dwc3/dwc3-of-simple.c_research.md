# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-of-simple.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-of-simple.c`
- Purpose: minimal OF glue for simple integrations that only need reset deassertion, bulk clock enable, child population, and basic PM.
- Key symbols/config: `struct dwc3_of_simple`; `need_reset` is set only for `rockchip,rk3399-dwc3` to toggle resets across suspend/resume; matched compatibles are Rockchip, Spreadtrum, Allwinner, HiSilicon, Intel Keem Bay.
- Dependencies/integration: uses `of_reset_control_array_get_optional_exclusive`, `clk_bulk_get_all`, `of_platform_populate`, and runtime PM, with a shared teardown helper used by remove and shutdown.
- Risks/study notes: no role/PHY/wrapper register handling exists here, so this file only fits “clock/reset wrapper” integrations; teardown asserts resets and releases clocks aggressively, which is simple but assumes no extra child-specific shutdown sequencing is required.
