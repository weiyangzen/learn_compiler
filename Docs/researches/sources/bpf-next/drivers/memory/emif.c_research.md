# Research: sources/bpf-next/drivers/memory/emif.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/emif.c`
- Purpose: main TI EMIF SDRAM controller driver for LPDDR2-class devices; handles controller setup, low-power policy, temperature polling/interrupts, register caching, and debugfs inspection.
- Important symbols/config: `struct emif_data`; globals `emif1`, `device_list`, `emif_lock`; initialization in `emif_onetime_settings()`; DT/platform-data parsing in `of_get_memory_device_details()` and `get_device_details()`; temp handling in `handle_temp_alert()`/`emif_threaded_isr()`.
- Dependencies/integration: relies on `emif.h` register definitions, JEDEC data from `jedec_ddr.h`/`jedec_ddr_data.c`, OF helpers from `of_memory.c`, debugfs, threaded IRQs, and platform PM/reboot APIs.
- Risks/study notes: probe adds the device to `device_list` before later failure points and does not remove it on error; many flows are LPDDR2-specific despite generic naming; custom config and timing fallback behavior is permissive and may silently use JEDEC defaults; DVFS/frequency-update integration is incomplete (`TODO` path in `do_freq_update()`).
