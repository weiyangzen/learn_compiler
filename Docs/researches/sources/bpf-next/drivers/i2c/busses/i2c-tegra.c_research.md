# Research: sources/bpf-next/drivers/i2c/busses/i2c-tegra.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-tegra.c`
- Purpose: Main NVIDIA Tegra MMIO I2C master driver covering many SoC generations, including packet-mode transfers, optional DMA, bus-clear recovery, runtime PM, multi-master mutexing, ACPI/DT matching, and per-SoC timing/feature tables.
- Important symbols/config: `struct tegra_i2c_hw_feature` captures per-generation register layout and capabilities; `struct tegra_i2c_dev` holds adapter, clocks, DMA state, completions, current transfer state, and runtime flags. Core flow is `tegra_i2c_init()` for controller/timing setup, `tegra_i2c_xfer_msg()` for one packetized message, `tegra_i2c_isr()` for FIFO/error/completion handling, and helper paths for DMA submission, mutex lock/unlock, FIFO fill/empty, bus clear, and packet-header generation. Key DT/firmware inputs are timing properties parsed by `i2c_parse_fw_timings()` and `multi-master`.
- Dependencies/integration: Integrates with bulk clocks, reset via `device_reset()`, optional DMAEngine, runtime/system PM, pinctrl, ACPI, I2C bus recovery, and several SoC-specific register maps/features selected from OF/ACPI match tables.
- Risks/study notes: This file has several orthogonal complexity axes: SoC variant register maps, packetized protocol framing, PIO vs DMA, HS/FMP timing, IRQ-safe atomic polling, and multi-master mutexing. Error paths often reinitialize the controller and may invoke bus recovery. Best study path is feature tables, `tegra_i2c_init()`, single-message transfer setup, then IRQ/DMA/error recovery interactions.
