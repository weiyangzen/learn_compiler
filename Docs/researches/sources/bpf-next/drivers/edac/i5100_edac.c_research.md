# Research: sources/bpf-next/drivers/edac/i5100_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i5100_edac.c`
- Purpose: EDAC driver for Intel 5100 memory controllers, including scrubbing maintenance and debugfs-backed error injection.
- Important symbols: controller/status/error register helpers, `struct i5100_priv`, chip-select/DIMM mapping helpers `i5100_rank_to_slot()` and `i5100_init_dimm_csmap()`, log readers `i5100_read_log()`/`i5100_check_error()`, scrub control `i5100_refresh_scrubbing()`/`i5100_set_scrub_rate()`, injection support `i5100_do_inject()` and debugfs setup.
- Dependencies: multiple PCI devices/functions (MC, channel MMIO, injection), delayed work, debugfs helpers from EDAC core, SPD reads via chipset-specific command/status registers.
- Integration role: builds an EDAC MC over two independent channels, infers DIMM rank counts from SPD, maintains one-shot hardware scrubbing as periodic software refresh, reports recoverable/unrecoverable events, and exposes low-level injection knobs in debugfs.
- Risks: DIMM-to-chip-select mapping is heuristic and explicitly “not the only way” according to comments. SPD reads are polled with short busy waits and can fail silently into zero-rank slots. Error injection relies on undocumented/experimental device 19 behavior.
- Study notes: this file mixes reporting, topology discovery, scrubbing policy, and injection; `struct i5100_priv` is the best map of those responsibilities.
