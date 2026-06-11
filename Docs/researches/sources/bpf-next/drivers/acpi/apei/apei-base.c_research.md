# Research: sources/bpf-next/drivers/acpi/apei/apei-base.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/apei/apei-base.c`
Purpose: shared APEI infrastructure for ERST/EINJ action-table interpretation, generic-address register access, resource reservation, debugfs exposure, and `_OSC` setup.

Important symbols/configuration: interpreter APIs `apei_exec_ctx_init`, `apei_exec_read/write_register`, `apei_exec_read/write_register_value`, `apei_exec_noop`, `__apei_exec_run`, `apei_exec_pre_map_gars`, `apei_exec_post_unmap_gars`, `apei_exec_collect_resources`; resource APIs `apei_resources_add/sub/request/release/fini`; GAR accessors `apei_map_generic_address`, `apei_read`, `apei_write`; platform hooks `arch_apei_enable_cmcff`, `arch_apei_report_mem_error`, and `arch_apei_filter_addr`; `apei_osc_setup`.

Dependencies/integration: depends on ACPI/WHEA table structs, OSL memory/port accessors, Linux resource APIs, debugfs, ACPI NVS enumeration, and the internal contract in `apei-internal.h`. It is the common substrate underneath BERT/ERST/EINJ/GHES-style consumers.

Risks: interpreter correctness depends on firmware action tables being well-formed; invalid instruction indices and GAR descriptors are detected but still firmware-facing failure points. Resource merging/subtraction manipulates linked interval lists and is subtle around overlap/splitting behavior. `__apei_exec_run` supports instruction-pointer rewinds/gotos, so flow tracing is not linear.

Study notes: `apei_check_gar` is a key validator, including BIOS bug fixups for access width. `apei_resources_request` subtracts already-reserved, NVS, and arch-filtered regions before `request_mem_region`/`request_region`.
