# Research: sources/bpf-next/drivers/firmware/efi/cper.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/cper.c`
- Purpose: generic CPER support: record IDs, severity helpers, bit-string formatting, validation, and section-specific pretty-printers for processor, memory, PCIe, firmware, ARM, IA, and CXL protocol records.
- Important symbols: `cper_next_record_id()`, `cper_severity_str()`, `cper_bits_to_str()`, `cper_mem_err_location()`, `cper_dimm_err_location()`, `cper_estatus_print()`, `cper_estatus_check()`.
- Dependencies: ACPI/APEI status section iteration, DMI memory-device lookup, PCIe AER types, optional ARM/x86/CXL decoders.
- Integration role: central CPER decoding library used by GHES/BERT and other error-reporting paths.
- Risks: firmware record correctness is variable; code validates headers and section sizes, but many printers still depend on validation bits and embedded lengths. DMI-based DIMM labeling is opportunistic and may report “not present”.
