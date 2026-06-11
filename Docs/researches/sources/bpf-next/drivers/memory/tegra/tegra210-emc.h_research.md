# Research: sources/bpf-next/drivers/memory/tegra/tegra210-emc.h

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc.h`
- Purpose: shared register map, timing-table schema, and helper API for the Tegra210 EMC driver family; this is the contract between SoC-specific EMC code and the generic clock/training logic.
- Important symbols: hundreds of `EMC_*` register offsets/bitfields; index enums like `burst_regs_list` and `trim_regs_list` define positional meaning inside serialized timing tables; size constants such as `BURST_REGS_SIZE`, `TRIM_REGS_SIZE`, `DRAM_CLKTREE_NUM` constrain table parsing and array layout.
- Core data structures: `tegra210_emc_timing` is the full per-frequency timing/training payload; `tegra210_emc_table_register_offsets` maps serialized table indexes to hardware offsets; `tegra210_emc` is the runtime controller state including mapped registers, training timers, selected timing tables, debugfs limits, and provider hookup.
- Dependencies: Linux clock, MMIO, platform, timer, spinlock, atomic, and Tegra MC/clock infrastructure via forward-declared `struct tegra_mc` and `tegra210_clk_emc_provider`.
- Integration role: consumers use the inline MMIO helpers, table metadata, and exported function prototypes to perform DVFS clock changes, DLL control, mode register reads, refresh mode changes, and periodic compensation.
- Risks: table/index enums must stay aligned with firmware/DT timing blob layout; the many shift/mask macros make off-by-one and wrong-field programming easy; helper `ccfifo_writel()` depends on exact stall/address encoding; `div_o3()` rounds up manually and is timing-critical.
- Study notes: follow how `*_INDEX` enums correspond to array positions inside `tegra210_emc_timing`; the `sequence` abstraction suggests revision-specific clock-change flows live in separate source files like `tegra210-emc-r21021.c`.
