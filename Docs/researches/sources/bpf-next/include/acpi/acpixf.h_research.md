# Research: sources/bpf-next/include/acpi/acpixf.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpixf.h`
- Purpose: main ACPICA external interface header, combining public globals, compile-time interface-shaping macros, and the full exported ACPICA function surface.
- Important symbols: version tag `ACPI_CA_VERSION`; global-definition helpers `ACPI_GLOBAL`/`ACPI_INIT_GLOBAL`; runtime knobs like `acpi_gbl_enable_interpreter_slack`, `acpi_gbl_do_not_use_xsdt`, `acpi_dbg_level`, `acpi_gbl_FADT`; interface-shaping macros `ACPI_HW_DEPENDENT_RETURN_*`, `ACPI_MSG_DEPENDENT_RETURN_VOID`, `ACPI_DBG_DEPENDENT_RETURN_VOID`; major APIs such as `acpi_initialize_tables`, `acpi_walk_namespace`, `acpi_evaluate_object`, table load/unload, GPE/event handlers, resource walking, sleep/timer APIs, and error/debug printers.
- Dependencies/integration: includes `acconfig.h`, `actypes.h`, `actbl.h`, and `acbuffer.h`; this is the core public API that external code and the Linux ACPI layer consume.
- Risks/study notes: many interfaces compile to inline stubs depending on `ACPI_REDUCED_HARDWARE`, `ACPI_NO_ERROR_MESSAGES`, `ACPI_DEBUG_OUTPUT`, `ACPI_APPLICATION`, and `ACPI_DEBUGGER`; global state lives here, so studying this file clarifies which ACPICA behaviors are runtime-tunable versus build-time-fixed.
