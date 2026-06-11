# Research: sources/bpf-next/drivers/soundwire/bus.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/bus.c`
Purpose: core SoundWire bus implementation covering master add/remove, synchronous/deferred transfers, paging-aware register I/O helpers, enumeration/device-number assignment, alert handling, and clock-stop orchestration. Important symbols: `sdw_bus_master_add()`, `sdw_bus_master_delete()`, `sdw_transfer()`, `sdw_fill_msg()`, `sdw_handle_slave_status()`, `sdw_program_device_num()`, `sdw_bus_prep_clk_stop()`, `sdw_bus_clk_stop()`, `sdw_bus_exit_clk_stop()`, and BPT helpers. Dependencies: firmware discovery (`sdw_acpi_find_slaves()` / `sdw_of_find_slaves()`), master/slave ops tables, runtime PM, IRQ plumbing, debugfs, and SoundWire register/spec constants.

Integration role: this is the subsystem center; vendor masters implement low-level ops, while this file provides shared bus semantics, device lifecycle, enumeration, and interrupt/status interpretation. Risks: status handling is complex and highly stateful, especially around device 0 enumeration and repeated alert re-reads; cross-page reads/writes are intentionally split into multiple transfers, so callers cannot assume one lock-held transaction; many flows tolerate `-ENODATA` as “ignored,” which is correct for SoundWire but easy to mishandle when debugging. Study notes: `slave->dev_num_sticky` preserves assigned numbers across reattach, and alert handling can invoke codec-driver callbacks plus nested IRQ delivery.
