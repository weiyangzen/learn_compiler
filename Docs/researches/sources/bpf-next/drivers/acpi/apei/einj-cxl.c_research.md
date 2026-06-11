# Research: sources/bpf-next/drivers/acpi/apei/einj-cxl.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/einj-cxl.c`
- Purpose: CXL-facing wrapper layer around the generic EINJ core, translating CXL port or RCH inputs into the generic injection API.
- Important symbols: `einj_cxl_available_error_type_show()`, `cxl_dport_get_sbdf()`, `einj_cxl_inject_rch_error()`, `einj_cxl_inject_error()`, `einj_cxl_is_initialized()`, plus the `einj_cxl_error_type_string[]` table.
- Dependencies: exported symbols from `einj-core.c`, `struct pci_dev`, CXL namespace exports (`EXPORT_SYMBOL_NS_GPL(..., "CXL")`), ACPI EINJ CXL error bit definitions.
- Integration role: gives CXL code a narrower API that validates error types, derives SBDF for downstream ports, and routes MMIO-base RCH injections through `einj_cxl_rch_error_inject()`.
- Risks: hardcoded flag literals `0x2` and `0x4` correspond to memory/SBDF selection and must stay aligned with core flag definitions; availability reporting only consults `ACPI_EINJ_GET_ERROR_TYPE`, not the v2 path.
- Study notes: this file is thin by design; most semantics live in `einj-core.c`, while this file mainly preserves CXL-specific call shapes and symbol namespace boundaries.
