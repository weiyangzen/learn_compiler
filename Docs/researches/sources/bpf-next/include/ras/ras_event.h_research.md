# Research: sources/bpf-next/include/ras/ras_event.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/ras/ras_event.h`
Purpose: tracepoint definitions for RAS/error reporting across ACPI extlog, EDAC memory-controller events, ARM processor CPER records, non-standard CPER sections, and PCIe AER. Important symbols: `TRACE_EVENT(extlog_mem_event)`, `mc_event`, `arm_event`, `non_standard_event`, `aer_event`, with config guards `CONFIG_ACPI_EXTLOG` and `CONFIG_PCIEAER`, plus error name tables for AER flag decoding. Dependencies/integration: depends on Linux tracepoint machinery and RAS data structures from EDAC/CPER/AER/PCI; included into trace generation via `define_trace.h`, so field layout and print formats are ABI-like for tracing users. Risks are large dynamic payload copying (`__dynamic_array`, `memcpy`), print-format stability, and compile-time sensitivity to referenced helpers/macros such as `cper_mem_err_pack()` and `__print_flags`; study note: treat this as trace ABI, not just logging text.
