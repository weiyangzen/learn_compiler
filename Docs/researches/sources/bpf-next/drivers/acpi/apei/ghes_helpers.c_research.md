# Research: sources/bpf-next/drivers/acpi/apei/ghes_helpers.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/ghes_helpers.c`
- Purpose: helper validation and work-item preparation for CXL CPER protocol error sections.
- Important symbols: `cxl_cper_sec_prot_err_valid()`, `cxl_cper_setup_prot_err_work_data()`.
- Dependencies: CXL event/protocol structures, AER severity mapping, kernel ratelimited logging.
- Integration role: used by GHES CXL paths to reject malformed protocol-error sections and copy the relevant payload/DVSEC/RAS capability data into a deferred work structure.
- Risks: validation is intentionally narrow. It checks required valid bits and exact RAS capability length, but otherwise trusts layout after `prot_err + 1` plus `dvsec_len`.
- Study notes: `cxl_cper_setup_prot_err_work_data()` accepts only a fixed set of agent types and converts GHES severity into AER severity for downstream consumers.
