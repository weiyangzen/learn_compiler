# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/main.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/main.h`
- Purpose: shared core declarations and platform data for bus backends and probe code.
- Important symbols: `struct wfx_platform_data` (`file_fw`, `file_pds`, `gpio_wakeup`, `use_rising_clk`), `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_api_older_than()`, `wfx_send_pds()`.
- Integration/risk/study notes: shows how bus-specific probe code selects firmware/PDS assets and wakeup behavior. Small but essential for cross-file wiring.
