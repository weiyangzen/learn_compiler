# Research: sources/bpf-next/tools/power/acpi/tools/acpidbg/acpidbg.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidbg/acpidbg.c`
Purpose: interactive or batch-mode bridge between user space and kernel ACPI debugger exposed at `/sys/kernel/debug/acpi/acpidbg`.

Important symbols/configuration: circular buffers `acpi_aml_cmd_crc` and `acpi_aml_log_crc` hold command/log traffic; select-loop `acpi_aml_loop()` multiplexes stdin/stdout with the debugfs file; batch mode tracks prompt parsing with states like `ACPI_AML_LOG_START`, `ACPI_AML_PROMPT_STOP`, `ACPI_AML_PROMPT_ROLL`; CLI supports `-b`, `-f`, `-h`.

Dependencies: ACPICA prompt constants, Linux `circ_buf` macros from kernel headers, `select`, `fcntl`, nonblocking I/O.

Integration role: userspace console for sending AML debugger commands and handling prompt-aware batch automation.

Risks/study notes: assumes power-of-two buffer size for `circ_buf`; batch prompt detection is byte-by-byte and tightly coupled to ACPICA prompt characters; nonblocking/stdout changes affect the process globally; error handling is mostly immediate exit.
