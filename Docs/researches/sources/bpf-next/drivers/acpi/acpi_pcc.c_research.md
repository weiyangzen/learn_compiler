# Research: sources/bpf-next/drivers/acpi/acpi_pcc.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_pcc.c`
- Purpose: installs the ACPI PCC OperationRegion handler and routes AML buffer accesses over PCC mailbox channels.
- Important symbols: `struct pcc_data`, `pcc_rx_callback()`, `acpi_pcc_address_space_setup()`, `acpi_pcc_address_space_handler()`, `pcc_ctx`, and `acpi_init_pcc()`.
- Dependencies/integration: bridges ACPICA `ACPI_ADR_SPACE_PLATFORM_COMM` to the PCC mailbox layer (`pcc_mbox_request_channel`, `mbox_send_message`, completions, shared memory buffers).
- Risks/study notes: the handler ignores `addr`/`bits` and always copies `ctx.length` bytes to and from shared memory, so the model is whole-buffer command exchange rather than fine-grained field access. Timeout policy is a fixed multiplier over nominal channel latency.
