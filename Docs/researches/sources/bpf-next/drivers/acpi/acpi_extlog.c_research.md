# Research: sources/bpf-next/drivers/acpi/acpi_extlog.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_extlog.c`
- Purpose: x86 extended MCA error-log driver. It locates firmware eMCA log structures, maps them, and feeds decoded CPER records into printk, tracepoints, PCIe AER, and CXL handlers.
- Important symbols: `struct extlog_l1_head`, DSM UUID/path discovery in `extlog_get_l1addr()`, `extlog_elog_entry_check()`, notifier `extlog_mce_dec`, `extlog_print()`, and init-time memory-region mapping in `extlog_init()`.
- Dependencies/integration: tightly coupled to x86 MCE, APEI/CPER, EDAC/RAS, optional PCIe AER and CXL error plumbing, and firmware-exposed memory ranges.
- Risks/study notes: highly firmware-dependent; any region conflict or malformed header disables the feature. The section-type dispatch is worth reading carefully. One visible logic point to verify later is `extlog_cxl_cper_handle_prot_err()`, where the validity predicate is used as an early-return gate.
