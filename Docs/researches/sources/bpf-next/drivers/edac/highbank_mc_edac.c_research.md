# Research: sources/bpf-next/drivers/edac/highbank_mc_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/highbank_mc_edac.c`
- Purpose: EDAC memory-controller driver for Calxeda Highbank/ECX-2000 DDR ECC hardware.
- Important symbols: register offsets for error and interrupt blocks, `struct hb_mc_drvdata`, IRQ handler `highbank_mc_err_handler()`, injection support via `highbank_mc_err_inject()` and `inject_ctrl` sysfs attribute, settings tables `hb_settings`/`mw_settings`.
- Dependencies: platform/OF APIs, EDAC MC core, selected per-compatible offsets via `of_device_id.data`.
- Integration role: maps controller MMIO, validates ECC enablement, exposes a single-DIMM logical topology, registers IRQ-based reporting, and optionally permits syndrome injection through a device attribute.
- Risks: DIMM geometry is intentionally synthetic (“Only a single 4GB DIMM is supported” in code), so reported topology is simplified. Error address decoding reports only row/channel `0`, without richer topology mapping.
- Study notes: the compatible-specific `err_offset`/`int_offset` abstraction is the main difference between Highbank and ECX-2000 handling.
