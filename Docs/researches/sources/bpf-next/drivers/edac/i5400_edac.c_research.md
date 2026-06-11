# Research: sources/bpf-next/drivers/edac/i5400_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i5400_edac.c`
- Purpose: EDAC driver for Intel 5400 (Seaburg) FB-DIMM memory controllers.
- Important symbols: error mask taxonomy (`EMASK_M*`, `ERROR_*` groups), device bundle `struct i5400_pvt`, error readers `i5400_get_error_info()`, nonrecoverable path `i5400_proccess_non_recoverable_info()`, nonfatal path `i5400_process_nonfatal_error_info()`, DIMM sizing via `calculate_dimm_size()` and `i5400_init_dimms()`.
- Dependencies: multiple chipset PCI functions/devices, EDAC MC core, generic PCI parity EDAC.
- Integration role: similar architectural role to `i5000_edac.c`, but adapted to 5400-specific register layouts and error taxonomy; builds a 3-layer EDAC topology of branch/channel/slot DIMMs and reports Intel FB-DIMM events.
- Risks: naming and register reuse are messy, with comments calling out differences from i5000 and even a misspelled function name (`proccess`). The driver assumes fixed maximum geometry (`MAX_BRANCHES`, `CHANNELS_PER_BRANCH`, `DIMMS_PER_CHANNEL`) and then filters actual presence via MTR/AMB-present bits.
- Study notes: the 5400 driver is structurally close to i5000 but not identical; comments explicitly warn that some log fields changed registers, so direct copy assumptions are unsafe.
