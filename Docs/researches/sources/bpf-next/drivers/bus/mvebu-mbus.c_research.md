# Research: sources/bpf-next/drivers/bus/mvebu-mbus.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/mvebu-mbus.c`
- Purpose: Marvell EBU MBUS address-window driver for Kirkwood/Armada/Dove/Orion/MV78xx0. It discovers SDRAM decode windows, exposes them through `mv_mbus_dram_info*()`, manages CPU-to-device windows through exported add/delete APIs, preserves state across suspend/resume, and exposes debugfs state.
- Important symbols: `struct mvebu_mbus_state`, `struct mvebu_mbus_soc_data`, `mvebu_mbus_read_window()`, `mvebu_mbus_setup_window()`, `mvebu_mbus_common_init()`, `mvebu_mbus_dt_init()`, `mvebu_mbus_add_window*_by_id()`, `mvebu_mbus_get_{dram,io}_win_info()`. SoC variation is table-driven via `of_mvebu_mbus_ids[]` plus per-SoC window-offset/remap callbacks.
- Dependencies/integration: MMIO-heavy driver using DT (`of_address_to_resource`, `of_range_parser`), memblock for the MBUS bridge hole, syscore suspend/resume, and debugfs. Child drivers depend on the exported DRAM target metadata and PCIe aperture helpers.
- Risks/study notes: window overlap checks ignore `target`/`attr` and only reject physical-range overlap; `mvebu_mbus_get_io_win_info()` appears off-by-one (`<= wbase + *size` rather than `size - 1`); setup only writes low base/remap fields, so practical addressing is constrained to visible low bits; debug output mixes inclusive/exclusive end conventions.
