# Research: sources/bpf-next/drivers/clk/stm32/reset-stm32.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/reset-stm32.c`
- Purpose: generic STM32 RCC reset-controller implementation used by the clock drivers.
- Important symbols:
  - `struct stm32_reset_data` stores MMIO base, optional clear offset, optional explicit reset line table, and embedded `reset_controller_dev`.
  - `stm32_get_reset_line()` either derives reset location from flat ID numbering (`bank = id / 32`) or looks up an explicit `reset_lines[]` entry.
  - `stm32_reset_update()` is the core assert/deassert path:
    - for set/clear-style registers, writes a single bit to set or clear address;
    - otherwise does locked read-modify-write.
  - `stm32_reset_status()` reads the raw bit.
  - `stm32_rcc_reset_init()` allocates controller state, fills `rcdev`, and registers it.
- Dependencies: Linux reset controller framework, MMIO accessors, spinlocks, and metadata from `reset-stm32.h`.
- Integration role: invoked by `stm32_rcc_init()` before clock registration so each RCC driver exposes reset lines from the same MMIO block.
- Risks:
  - Allocation uses plain `kzalloc_obj()` and registration uses non-devm `reset_controller_register()`; there is no visible unregister/free path in this subset.
  - If `reset_lines` is absent, derived addressing assumes dense 32-bit reset banks.
  - `status()` reads the set register bit directly even for set/clear designs; that is only correct if the set register is also readable as state.
- Study notes: reset support is intentionally small; the main variation point is whether a SoC supplies explicit `reset_lines[]` or uses implicit bit numbering.
