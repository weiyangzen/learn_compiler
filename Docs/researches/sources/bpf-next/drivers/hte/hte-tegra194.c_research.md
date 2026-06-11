# Research: sources/bpf-next/drivers/hte/hte-tegra194.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hte/hte-tegra194.c`
- Purpose: Tegra HTE provider driver for GPIO and LIC timestamp sources across Tegra194/234/264. It registers an `hte_chip`, translates consumer line IDs into hardware slice/bit IDs, services the hardware FIFO, and preserves enable state across suspend/resume.
- Important symbols: SoC-specific `tegra_hte_data` tables define line maps, slice counts, and timestamp clock rates; `tegra_hte_line_xlate()` handles both global-GPIO-number and DT-phandle translations; `tegra_hte_request()` / `tegra_hte_release()` integrate optional GPIO HW timestamp enable/disable; `tegra_hte_read_fifo()` converts hardware FIFO entries into `struct hte_ts_data` and pushes them with `hte_push_ts_ns()`.
- Dependencies/integration: depends on the HTE core (`devm_hte_register_chip`, `hte_push_ts_ns`), GPIO core (`gpiod_enable_hw_timestamp_ns`, `gpio_device_find_by_*`), platform/DT APIs, and provider-specific MMIO/IRQ resources.
- Risks: line mapping tables are hardware ABI and easy to get wrong; provider refuses enable/disable while per-slice suspend flag is set; FIFO timestamp conversion assumes timestamp period is power-of-two nanoseconds and uses `ctz()` shift instead of division. GPIO-provider matching differs between Tegra194 and later variants and can defer probe if the GPIO controller is not ready.
- Study notes: read `tegra_hte_line_xlate()` carefully; it is the key to understanding how consumer-visible IDs become provider-visible `line_id`. `tegra_hte_suspend_late()` / `resume_early()` save/restore per-slice enable registers, not queued timestamps.
