# Research: sources/bpf-next/drivers/acpi/acpi_dbg.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_dbg.c`
- Purpose: userspace bridge for the ACPICA AML debugger, exposing `/sys/kernel/debug/acpi/acpidbg` as a bidirectional command/log channel.
- Important symbols: `struct acpi_aml_io`, open-state flags (`ACPI_AML_*`), circular-buffer helpers, `acpi_aml_write_log()`, `acpi_aml_read_cmd()`, debugger thread creation, file ops, and registered `acpi_debugger_ops`.
- Dependencies/integration: depends on debugfs, ACPICA debugger callbacks, waitqueues, mutexes, and a single-reader model where opening the read side initializes the debugger thread.
- Risks/study notes: this is a state-machine-heavy file with multiple user/kernel producer-consumer paths. Fixed `PAGE_SIZE` ring buffers and `EAGAIN`/wait retries are central. Study the open/close path first; it defines all concurrency guarantees for the rest of the file.
