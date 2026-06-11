# Research: sources/bpf-next/drivers/acpi/apei/einj-core.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/einj-core.c`
- Purpose: main ACPI EINJ implementation for platform hardware error injection, including ACPI table discovery, firmware interpreter execution, trigger-table handling, parameter validation, and debugfs control surface.
- Important symbols/configuration: `acpi5`, `is_v2`, `param_extension`, `notrigger`; payload structs `set_error_type_with_address`, `einjv2_extension_struct`, `vendor_error_type_extension`; execution path `einj_exec_ctx_init()`, `__einj_get_available_error_type()`, `__einj_error_inject()`, `__einj_error_trigger()`; exported gatekeepers `einj_error_inject()`, `einj_cxl_rch_error_inject()`, `einj_validate_error_type()`, `einj_is_cxl_error_type()`.
- Dependencies: ACPI EINJ/WHEA table parsing, APEI executor/resource helpers from `apei-internal.h`, debugfs, memory mapping helpers, faux device lifecycle, kernel resource APIs, CXL error-type constants.
- Integration role: initializes as faux device `"acpi-einj"`, exposes debugfs knobs under `apei_get_debugfs_dir()/einj`, serializes firmware access with `einj_mutex`, and provides exported APIs used by other code such as CXL-specific injection helpers.
- Risks: firmware-facing paths are heavily table-driven and trust ACPI-provided register scripts; the code contains sanity checks, but malformed lengths/offsets, vendor extensions, or trigger-table resource conflicts remain the main danger area. Memory injections are constrained to non-MMIO ranges unless the dedicated CXL RCH path is used.
- Study notes: focus on the split between ACPI 4 parameter extension vs ACPI 5 `SET_ERROR_TYPE_WITH_ADDRESS`; note how EINJv2 component syndrome data is populated from debugfs into the in-memory parameter buffer immediately before `memcpy_toio()`.
