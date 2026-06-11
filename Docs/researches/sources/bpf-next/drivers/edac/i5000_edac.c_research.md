# Research: sources/bpf-next/drivers/edac/i5000_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i5000_edac.c`
- Purpose: EDAC driver for Intel 5000-class FB-DIMM memory controllers.
- Important symbols: very large register/bit taxonomy for fatal/nonfatal FB-DIMM errors; private device bundle `struct i5000_pvt`; error handlers `i5000_process_fatal_error_info()` and `i5000_process_nonfatal_error_info()`; DIMM sizing via `calculate_dimm_size()`/`i5000_init_csrows()`.
- Dependencies: multiple PCI functions/devices for system address, branch map/errors, FSB error regs, and branch devices; EDAC MC core plus generic PCI parity EDAC.
- Integration role: gathers data across several chipset PCI functions, derives DIMM geometry from MTR/AMB-present registers, enables controller error reporting, and classifies many Intel-specific error types into EDAC fatal/corrected/uncorrected events.
- Risks: topology mapping is nontrivial and uses an auxiliary `dimm_info[MAX_CSROWS][MAX_CHANNELS]` matrix rather than directly populating EDAC layers, which the file itself labels as awkward. Some “misc” nonfatal conditions are optionally logged as corrected errors via `misc_messages`.
- Study notes: channel/branch/rank decoding differs between fatal, nonfatal UE, and CE paths; the code uses different log registers/macros for each, so tracing one path at a time is easier.
