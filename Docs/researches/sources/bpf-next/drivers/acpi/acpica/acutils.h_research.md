# Research: sources/bpf-next/drivers/acpi/acpica/acutils.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acutils.h`
- Purpose: umbrella header for subsystem-wide utility APIs: checksuming, string/integer conversion, object copy/create/delete, evaluation helpers, locking, resource walking, error reporting, and more.
- Important symbols/config: message redirection macros for iASL (`ACPI_MSG_REDIRECT_BEGIN/END`), common prefixes (`ACPI_MSG_ERROR`, `ACPI_MSG_BIOS_WARNING`), callback typedefs (`acpi_walk_aml_callback`, `acpi_pkg_callback`), and a very large set of `acpi_ut_*` entry points.
- Integration role: this file is the shared utility surface for nearly every ACPICA subsystem, including debugger, compiler, evaluator, resource manager, table manager, and namespace logic.
- Dependencies: exports interfaces over internal objects, namespace nodes, walk states, buffers, exceptions, resource descriptors, UUID helpers, and OS abstraction services.
- Risks/study notes: this is a high-coupling header. Many functions are compile-time gated (`ACPI_DEBUG_OUTPUT`, `ACPI_ASL_COMPILER`, `ACPI_APPLICATION`, `ACPI_DBG_TRACK_ALLOCATIONS`), so behavior and available interfaces vary by build. The breadth makes it a useful map of subsystem services but also a likely place for unintended dependency spread.
