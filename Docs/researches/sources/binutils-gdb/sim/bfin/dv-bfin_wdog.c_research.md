# Research: sources/binutils-gdb/sim/bfin/dv-bfin_wdog.c

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_wdog.c`
- Purpose: Blackfin watchdog device model exposing three MMRs mapped onto `struct bfin_wdog`: `ctl`, `cnt`, and `stat`, plus output ports for reset/NMI/GPI signaling.
- Important symbols: `bfin_wdog_enabled()` treats `WDEN/WDDIS` values as the enable gate; `bfin_wdog_io_write_buffer()` implements control semantics including write-1-clear of `WDRO`, preload/reload behavior for `CNT`/`STAT`; `bfin_wdog_port_event()` latches rollover and emits the selected `WDEV_*` event.
- Dependencies: simulator HW framework (`hw_*`, `set_hw_*`), Blackfin MMR helpers like `dv_bfin_mmr_require_16_32`, load/store helpers, and bit definitions from `dv-bfin_wdog.h`.
- Integration role: `attach_bfin_wdog_regs()` binds the device to the `reg` property and enforces `BFIN_MMR_WDOG_SIZE`; `dv_bfin_wdog_descriptor` registers the device under `"bfin_wdog"` for machine wiring in `machs.c`.
- Risks: timeout progression is not modeled yet (`XXX` comment, no scheduled event); disabled-state `STAT` write behavior is explicitly uncertain; model initializes only `ctl = WDDIS`, so power-on `cnt/stat` defaults are just zeroed allocation state.
- Study notes: the struct layout intentionally mirrors hardware register order, and `mmr_offset()` is used as the dispatch key, so ABI correctness depends on field ordering and type widths.
