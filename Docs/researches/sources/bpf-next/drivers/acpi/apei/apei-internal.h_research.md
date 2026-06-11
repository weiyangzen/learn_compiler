# Research: sources/bpf-next/drivers/acpi/apei/apei-internal.h

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/apei/apei-internal.h`
Purpose: internal interface contract for APEI core and its submodules.

Important symbols/configuration: `struct apei_exec_ins_type`, `struct apei_exec_context`, execution helpers `apei_exec_run` / `apei_exec_run_optional`, register-access flag `APEI_EXEC_INS_ACCESS_REGISTER`, instruction return code `APEI_EXEC_SET_IP`, resource container `struct apei_resources`, inline `cper_estatus_len`, and forward declarations for EINJ/CXL helpers.

Dependencies/integration: shared by `apei-base.c`, `bert.c`, and presumably other APEI implementation files not shown. Pulls in Linux ACPI definitions and exposes weak arch hook prototypes.

Risks: this header encodes the interpreter ABI; changes to context fields, instruction semantics, or resource conventions will affect multiple tables/consumers. The inline `cper_estatus_len` assumes either raw-data or structured-data layout, with no extra validation.

Study notes: this is the right entry point for understanding APEI’s mini-interpreter model before reading individual tables/drivers.
