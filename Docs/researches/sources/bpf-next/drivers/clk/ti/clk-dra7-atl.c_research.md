# Research: sources/bpf-next/drivers/clk/ti/clk-dra7-atl.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/clk-dra7-atl.c`
Purpose: runtime driver for DRA7 ATL (Audio Tracking Logic) clocks, not just static clockctrl data. `dra7_atl_desc` tracks one ATL instance’s software state (`probed`, `valid`, `enabled`, `bws`, `aws`, `divider`), while `dra7_atl_clock_info` carries device/MMIO context. Clock ops implement enable/disable/is_enabled/rate calculation/rate selection; enabling writes `ATLCR` with `divider - 1`, sets `SWEN`, and uses PM runtime around hardware access. Integration role: `of_dra7_atl_clock_setup()` registers individual ATL clock providers from DT, and the platform probe binds those logical clocks to the ATL hardware block via `"ti,provided-clocks"` plus per-instance child config nodes (`atl0`..`atl3`). Risks/study notes: enable can succeed even when `valid` is false, only logging a warning; `enabled` is cached in software rather than read from hardware; ordering matters because clocks may be requested before the platform driver probes, which is why the code replays `atl_clk_enable()` for pre-enabled instances.
