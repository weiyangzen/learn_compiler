# Research: sources/bpf-next/drivers/edac/i3200_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i3200_edac.c`
- Purpose: EDAC driver for Intel 3200/3210 memory hub controllers.
- Important symbols: 64-bit `MCHBAR` handling, `how_many_channels()`, ECC log helpers `eccerrlog_syndrome()`/`eccerrlog_row()`, error flow `i3200_get_and_clear_error_info()` and `i3200_process_error_info()`, DRB helpers `i3200_get_drbs()`/`drb_to_nr_pages()`.
- Dependencies: PCI config, MMIO via `ioremap()`, EDAC MC core, `io-64-nonatomic-lo-hi.h` for `readq()` support on split architectures.
- Integration role: discovers single vs dual channel mode, reads per-channel DRB/ECCERRLOG MMIO state, registers a polling EDAC MC, and reports CE/UE events.
- Risks: reported error strings still say `"i3000 UE"`/`"i3000 CE"` inside `i3200_process_error_info()`, which looks like a copy/paste bug in diagnostics. As with `i3000`, the double-read error snapshot handles one hardware race but not all loss scenarios.
- Study notes: the “stacked” memory layout detection (`i3200_is_stacked()`) affects how second-channel DRB deltas are interpreted; that logic is central to capacity reporting.
